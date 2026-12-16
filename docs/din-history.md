# DIN history (MHHS Programme DIN Log)

Design Issue Notifications (DINs) from the MHHS Programme DIN Log that affected the DIP Swagger.
The DIN numbers in the version-history comments of the `*-unresolved.yaml` files refer to these entries.

- **Source:** the final MHHS DIN Log (1,204 DINs, last raised July 2026). The log is no longer maintained,
  so this is a one-off export and won't be updated.
- **Scope:** 281 DINs, all with status Implemented - every implemented DIN the log marks as affecting the
  Swagger, plus any implemented DIN cited in a spec even where the log doesn't record the Swagger as affected.
  DINs that were deferred, closed or never completed are left out, as they did not change the spec.
- **Not included:** contact names and organisations.
- **Coverage:** the DIN Log covers spec versions up to 1.8.3 (September 2024). From 2.0.1 onwards the version
  history cites Avanade ADO / DCAB references instead.
- **Cited in specs** shows where each DIN appears in the current specs: `<spec> <version>` for a version-history
  line, `<spec> (inline)` for a comment next to the change. Blank means the change is not cited; for DINs before
  1.7 that is expected, as the 1.0-1.6 history was summarised rather than itemised.
- **Twin DINs:** in 2024 the 1.7.2 (IR7.2) and 1.7.3 (IR7.3) patch releases ran alongside IR8/IR8.1. A fix needed on
  both lines was raised as two DINs, cross-referenced in **Related**. The specs only carry the IR8 line, so the IR7.x
  twin is cited only as a note on its IR8 partner.
- **Layout:** a summary table, then a section per DIN with the issue as notified and the proposed solution.
  Select a DIN number in the table to jump to its section.
- A sortable copy of everything is in [din-history.csv](din-history.csv).

## Summary

| DIN | Raised | Title | Release | Cited in specs |
|---|---|---|---|---|
| [DIN-213](#din-213) | 01/02/2023 | *(no title in the log)* | Interim Release 1 |  |
| [DIN-225](#din-225) | 01/02/2023 | *(no title in the log)* | Interim Release 1 |  |
| [DIN-250](#din-250) | 06/04/2023 | Participant ID 10 digit number | Interim Release 2 | DataTypes (inline) |
| [DIN-261](#din-261) | 20/04/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-262](#din-262) | 20/04/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-263](#din-263) | 21/04/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-267](#din-267) | 02/05/2023 | RegX Validation Issue | Interim Release 2 |  |
| [DIN-269](#din-269) | 03/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-271](#din-271) | 10/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-273](#din-273) | 10/05/2023 | New MSN Data Type | Interim Release 2 |  |
| [DIN-274](#din-274) | 10/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-275](#din-275) | 10/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-276](#din-276) | 10/05/2023 | Data Classifications | Interim Release 2 |  |
| [DIN-277](#din-277) | 10/05/2023 | Data Owners in Data Catalouge | Interim Release 2 |  |
| [DIN-283](#din-283) | 16/05/2023 | ID Capitalisation | Interim Release 2 |  |
| [DIN-308](#din-308) | 23/05/2023 | S0 Block required property | Interim Release 2 |  |
| [DIN-309](#din-309) | 23/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-311](#din-311) | 23/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-313](#din-313) | 23/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-314](#din-314) | 23/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-315](#din-315) | 23/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-319](#din-319) | 24/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-322](#din-322) | 24/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-323](#din-323) | 24/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-337](#din-337) | 26/05/2023 | Swagger alignment to DES-138 | Interim Release 2 |  |
| [DIN-344](#din-344) | 26/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-345](#din-345) | 26/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-347](#din-347) | 26/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-348](#din-348) | 26/05/2023 | IF002 correction | Interim Release 2 |  |
| [DIN-350](#din-350) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-351](#din-351) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-353](#din-353) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-356](#din-356) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 | DataCatalogue (inline) |
| [DIN-357](#din-357) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 | RealCommonBlocks (inline) |
| [DIN-358](#din-358) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-364](#din-364) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-365](#din-365) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 | DataCatalogue (inline) |
| [DIN-366](#din-366) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-367](#din-367) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 | DataCatalogue (inline) |
| [DIN-368](#din-368) | 30/05/2023 | Swagger Alignment to DES-138 | Interim Release 2 |  |
| [DIN-374](#din-374) | 02/06/2023 | Message Replay & Requeue functionality | Interim Release 2 |  |
| [DIN-375](#din-375) | 02/06/2023 | Interface webhook configuration | Interim Release 2 |  |
| [DIN-410](#din-410) | 14/06/2023 | DI-487 definition incorrect for REP-002 on Swagger | Interim Release 2 | DataCatalogue (inline) |
| [DIN-447](#din-447) | 21/06/2023 | Conditional Mandatory not applied in Swagger correctly | Interim Release 3 | Interfaces-EventCodes (inline) |
| [DIN-448](#din-448) | 21/06/2023 | Mandatory fields not applied correctly in S1 block | Interim Release 3 | RealCommonBlocks (inline) |
| [DIN-456](#din-456) | 23/06/2023 | Swagger Correction - DI-844 | Interim Release 3 |  |
| [DIN-460](#din-460) | 26/06/2023 | PIF-019 structure & Principle -&gt; Principal | Interim Release 3 |  |
| [DIN-461](#din-461) | 26/06/2023 | Misalignment between DES-138 and Swagger for DIP Connection Provider ID | Interim Release 3 |  |
| [DIN-463](#din-463) | 27/06/2023 | No ability de-register from receiving Status messages in Swagger | Interim Release 3 | SubmitEvents 1.3 |
| [DIN-464](#din-464) | 27/06/2023 | Clarity required on values expected for /dip-channel/{id} for submitEvents on Swagger | Interim Release 3 | SubmitEvents 1.3; SubmitEvents (inline) |
| [DIN-471](#din-471) | 30/06/2023 | Update to REP-003 in ERI011B - ECS Reports External | Interim Release 3 | ECS-CommonBlocks (inline) |
| [DIN-476](#din-476) | 03/07/2023 | Inconsistency between enum fields and nullable definition | Interim Release 3 | DataCatalogue (inline) |
| [DIN-478](#din-478) | 03/07/2023 | IF-021 max number of days of consumption data | Interim Release 4 |  |
| [DIN-481](#din-481) | 06/07/2023 | REP-003 inconsistency between DES-138 | Interim Release 5 |  |
| [DIN-485](#din-485) | 10/07/2023 | Unable to identify Recipient on DELETE and some POST methods | Interim Release 4 | SubmitEvents 1.4 |
| [DIN-487](#din-487) | 11/07/2023 | Clarity on schema vs data validation failures, with updated examples. | Interim Release 4 |  |
| [DIN-488](#din-488) | 11/07/2023 | Correct Reporting Cat vs Swagger | Interim Release 4 |  |
| [DIN-490](#din-490) | 11/07/2023 | Level 1 validation clarity for POST /statusmessage be the same as for POST /dip-channel/{id} | Interim Release 5 |  |
| [DIN-503](#din-503) | 13/07/2023 | S1.senderUniqueReference interface component is too small to identify the message interface | Interim Release 4 | DataTypes 1.4 |
| [DIN-505](#din-505) | 13/07/2023 | DUoS Tariff ID to hold values from 1-3 in length | Interim Release 4 |  |
| [DIN-510](#din-510) | 18/07/2023 | Properties on block B047 | Interim Release 4 | RealCommonBlocks 1.4 |
| [DIN-512](#din-512) | 18/07/2023 | Amendments to Swagger and ECS data catalogue REP-002 | Interim Release 4 | DataCatalogue 1.4 |
| [DIN-513](#din-513) | 18/07/2023 | Custom block correction REP-002 | Interim Release 4 | RealCommonBlocks 1.4 |
| [DIN-514](#din-514) | 18/07/2023 | Amendments to Swagger and ECS data catalogue REP-002a | Interim Release 4 | DataCatalogue 1.4 |
| [DIN-515](#din-515) | 18/07/2023 | Custom block correction REP-002a | Interim Release 4 | RealCommonBlocks 1.4 |
| [DIN-516](#din-516) | 18/07/2023 | Update DI-300 with Minimum value REP-003 | Interim Release 4 | DataCatalogue 1.4 |
| [DIN-519](#din-519) | 18/07/2023 | Max value change in swagger for DI-496 | Interim Release 4 | DataCatalogue 1.4 |
| [DIN-530](#din-530) | 18/07/2023 | Wrong data item referenced in swagger | Interim Release 4 |  |
| [DIN-532](#din-532) | 18/07/2023 | Wrong data item referenced in swagger | Interim Release 4 | DataCatalogue 1.4; RealCommonBlocks 1.4 |
| [DIN-544](#din-544) | 19/07/2023 | Level 4 Validation - Multiple response codes | Interim Release 5 |  |
| [DIN-546](#din-546) | 20/07/2023 | Incorrect data item referenced in swagger- REP004 | Interim Release 4 |  |
| [DIN-547](#din-547) | 20/07/2023 | Missing data item in swagger | Interim Release 4 | DataCatalogue 1.4; RealCommonBlocks 1.4 |
| [DIN-552](#din-552) | 20/07/2023 | UTF-8 Encoding for JSON | Interim Release 4 |  |
| [DIN-559](#din-559) | 24/07/2023 | Clarification of Appointment Scenario Code (Linked MPANs) | Interim Release 4 |  |
| [DIN-564](#din-564) | 17/07/2023 | Mandatory Nullable on Swagger | Interim Release 5 |  |
| [DIN-567](#din-567) | 25/07/2023 | Mismatch between Swagger YAML definition in DES-138 and Swagger 1.4 - Swagger Incorrect | Interim Release 4 | RealCommonBlocks 1.4 |
| [DIN-571](#din-571) | 27/07/2023 | Inconsistency for DI-980 Response Message(s) | Interim Release 4 | RealCommonBlocks 1.4 |
| [DIN-577](#din-577) | 27/07/2023 | DT-983 and DT-000 are missing IF-040 / PUB-040 | Interim Release 4 | DataTypes 1.4 |
| [DIN-587](#din-587) | 01/08/2023 | Mis-alignment between R0 mandatory in Swagger vs DES-138 | Interim Release 5 | Interfaces-EventCodes 1.5 |
| [DIN-602](#din-602) | 08/08/2023 | Add Interface, Event Code enumeration to Swagger for interface blocks | Interim Release 5 | Interfaces-EventCodes 1.5; Interfaces-EventCodes (inline); SubmitEvents 1.5 |
| [DIN-603](#din-603) | 09/08/2023 | Clarity on A0 block being removed | Interim Release 5 |  |
| [DIN-604](#din-604) | 09/08/2023 | Clarity on B066 mandatory on IF-035 | Interim Release 5 |  |
| [DIN-625](#din-625) | 18/08/2023 | B092 should also be an array to allow MPRS to populate multiple rejections | Interim Release 5 | Interfaces-EventCodes 1.5 |
| [DIN-635](#din-635) | 04/09/2023 | Status Code needs tidying in StandardResponseBodyType | Interim Release 5 |  |
| [DIN-637](#din-637) | 04/09/2023 | Data Catalogue items incorrectly use maximum and minimum | Interim Release 5 | DataCatalogue 1.5; DataTypes 1.5 |
| [DIN-639](#din-639) | 04/09/2023 | DI-138-Customer-Direct-Contract-Data-Service-DIP-ID & DI-140-Customer-Direct-Contract-Metering-Service-DIP-ID to be nullable | Interim Release 5 | DataCatalogue 1.5 |
| [DIN-640](#din-640) | 05/09/2023 | Custom Block: B022, Field: Metering Point Postcode. Interface Catalogue specifies CMO as ‘M’ for IF-018, all other interfaces specify CMO as ‘O’. | Interim Release 5 | RealCommonBlocks 1.5 |
| [DIN-641](#din-641) | 05/09/2023 | Custom Block: B022, Field: Metering Point Postcode. Interface Catalogue specifies no min length, but min length of 6 specified in Swagger. | Interim Release 5 | DataTypes 1.5; RealCommonBlocks 1.5 |
| [DIN-643](#din-643) | 05/09/2023 | B029 Fields marked as mandatory | Interim Release 5 |  |
| [DIN-644](#din-644) | 05/09/2023 | DI-122 Profile Class has a minLength of 2 in Swagger. | Interim Release 5 | DataCatalogue 1.5 |
| [DIN-646](#din-646) | 05/09/2023 | DT-002N-MPAN requires a minLength of 13 | Interim Release 5 | DataTypes 1.5 |
| [DIN-647](#din-647) | 06/09/2023 | Replace reportId with interfaceId in the ECS reports | Interim Release 5 | Interfaces-EventCodes 1.5 |
| [DIN-648](#din-648) | 06/09/2023 | DI-496 data item | Interim Release 5 |  |
| [DIN-650](#din-650) | 06/09/2023 | Introduction of Compressed Payloads into DIP Messages | Interim Release 5 | ECS-Reports 1.5; Interfaces-EventCodes 1.5; SubmitEvents 1.5 |
| [DIN-652](#din-652) | 07/09/2023 | DI-091-Number-Of-Displayed-Register-Digits update in DES138 to reflect the range 0-9 | Interim Release 5 | DataCatalogue (inline) |
| [DIN-653](#din-653) | 07/09/2023 | MO block removed from IF-047 | Interim Release 5 | Interfaces-EventCodes 1.5 |
| [DIN-654](#din-654) | 07/09/2023 | DI-130 RMP and DI-131 MP status maxlength | Interim Release 5 | DataCatalogue 1.5 |
| [DIN-655](#din-655) | 08/09/2023 | Add a set no additional properties to false | Interim Release 5 | ECS-Reports 1.5; Interfaces-EventCodes 1.5; RealCommonBlocks 1.5 |
| [DIN-656](#din-656) | 11/09/2023 | All S1 properties to be mandatory | Interim Release 5 | RealCommonBlocks 1.5 |
| [DIN-659](#din-659) | 12/09/2023 | Update REP007 | Interim Release 5 | ECS-Reports 1.5 |
| [DIN-662](#din-662) | 14/09/2023 | Update Sort Code and Account Number validation | Interim Release 5 | DataTypes 1.5 |
| [DIN-663](#din-663) | 14/09/2023 | There are missing regular expressions that would improve the swagger schema validation | Interim Release 5 | DataTypes 1.5 |
| [DIN-666](#din-666) | 15/09/2023 | Data Type / Data Type Reference inconsistencies in DES-138. | Interim Release 5 | DataCatalogue 1.5 |
| [DIN-667](#din-667) | 16/09/2023 | Mandatory / Optional blocks inconsistencies between DES-138 & Swagger | Interim Release 5 | RealCommonBlocks 1.5 |
| [DIN-668](#din-668) | 17/09/2023 | Nullable / Optional Data Type / property inconsistencies between DES-138 & Swagger | Interim Release 5 |  |
| [DIN-669](#din-669) | 18/09/2023 | Min / Max Values inconsistencies between DES-138 & Swagger | Interim Release 5 |  |
| [DIN-670](#din-670) | 15/09/2023 | Unclear whether webhook URL's accept ports | Interim Release 5 |  |
| [DIN-672](#din-672) | 19/09/2023 | B033 has 9 required fields, but only available. Naming is also inconsistent for some of the required fields that do not exist. | Interim Release 5 |  |
| [DIN-673](#din-673) | 21/09/2023 | Floating Point number regexes | Interim Release 5 | DataTypes 1.5 |
| [DIN-677](#din-677) | 26/09/2023 | Additional information added to IF-020 for Linked MPANs | Interim Release 5 |  |
| [DIN-680](#din-680) | 27/09/2023 | Update to DI-322/DI-323 MHHS data type | Interim Release 6 | DataCatalogue 1.6; DataTypes 1.6; DataTypes (inline) |
| [DIN-684](#din-684) | 03/10/2023 | Addition of REP-003A | Interim Release 6 | DataTypes 1.6; DataTypes (inline); ECS-CommonBlocks (inline); ECS-Reports 1.6; Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline); RealCommonBlocks 1.6; SubmitEvents 1.6 |
| [DIN-689](#din-689) | 05/10/2023 | Minor updates to DES138/Swagger for Sims& Ems audit | Interim Release 5.1 | DataCatalogue (inline); RealCommonBlocks (inline) |
| [DIN-694](#din-694) | 06/10/2023 | Update IF-007-EnergisationStatusChange event code | Interim Release 5.1 | Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline) |
| [DIN-696](#din-696) | 06/10/2023 | IF-018 mandatory blocks for Energy Direction & NUM Indicatory | Interim Release 5.1 | Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline) |
| [DIN-697](#din-697) | 06/10/2023 | Add required fields to IF-023 | Interim Release 5.1 | Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline) |
| [DIN-698](#din-698) | 06/10/2023 | Add required field to IF-040 | Interim Release 5.1 | Interfaces-EventCodes (inline) |
| [DIN-699](#din-699) | 06/10/2023 | IF-036 DSAppActive optional B068 block | Interim Release 5.1 | Interfaces-EventCodes (inline) |
| [DIN-700](#din-700) | 09/10/2023 | Recipient ID specified twice in replay/requeue API | Interim Release 5.1 | SubmitEvents 1.5.1 |
| [DIN-708](#din-708) | 09/10/2023 | IF-004 B093 block is mandatory | Interim Release 5.1 |  |
| [DIN-709](#din-709) | 09/10/2023 | IF-021 and IF-014 custom block differences | Interim Release 6 | Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline) |
| [DIN-710](#din-710) | 09/10/2023 | IF-016 requires update to include IF-013 variant | Interim Release 6 | Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline); SubmitEvents 1.6 |
| [DIN-713](#din-713) | 10/10/2023 | Rel 1.2.1 S1 updates in swagger | Interim Release 2.1 |  |
| [DIN-714](#din-714) | 10/10/2023 | Rel 1.2.1. B033 updates in swagger | Interim Release 2.1 |  |
| [DIN-715](#din-715) | 10/10/2023 | Rel 1.2.1. D091 update | Interim Release 2.1 |  |
| [DIN-719](#din-719) | 11/10/2023 | Update to DI-103 Configurable Register Id to min length of 1, max length of 2 | Interim Release 5.1 | DataCatalogue 1.5.1; DataCatalogue (inline) |
| [DIN-720](#din-720) | 11/10/2023 | Update to DI-122 Profile Class to min length of 1, max length of 2 | Interim Release 5.1 | DataCatalogue 1.5.1; DataCatalogue (inline) |
| [DIN-722](#din-722) | 12/10/2023 | Remove Recipient Roles from A0.always object. | Interim Release 5.1 | RealCommonBlocks 1.5.1; RealCommonBlocks (inline) |
| [DIN-723](#din-723) | 12/10/2023 | OffPeakDeclarationProportion spelt on B097 spelt incorrect | Interim Release 5.1 |  |
| [DIN-724](#din-724) | 12/10/2023 | DT-000 Interface ID to include REP-002A & IF-004 | Interim Release 5.1 | DataTypes 1.5.1 |
| [DIN-729](#din-729) | 17/10/2023 | DI-838 to include null on the enum values | Interim Release 6 | DataCatalogue 1.6; DataCatalogue (inline) |
| [DIN-731](#din-731) | 18/10/2023 | Swagger does not resolve ECS reports | Interim Release 6 | Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline) |
| [DIN-745](#din-745) | 27/10/2023 | DI-120 Additional Information should be mandatory nullable | Interim Release 7 | DataCatalogue (inline) |
| [DIN-748](#din-748) | 27/10/2023 | Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength | Interim Release 6 | DataCatalogue 1.6; DataCatalogue (inline) |
| [DIN-749](#din-749) | 27/10/2023 | SchemaBug - DipMessage.payload is not a required property | Interim Release 6 | SubmitEvents 1.6; SubmitEvents (inline) |
| [DIN-766](#din-766) | 07/11/2023 | Clarity required on values expected for /dip-channel/{id} for submitEvents on Swagger | Interim Release 2.2 |  |
| [DIN-767](#din-767) | 13/11/2023 | Swagger incorrect for IF-043 | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-768](#din-768) | 13/11/2023 | Event Code inconsistency between Swagger and ECS Reports for REP-901 | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-769](#din-769) | 13/11/2023 | Updates to MHHSP-ERI011B (IR5) not reflected in the swagger | Interim Release 7 | DataCatalogue 1.7 |
| [DIN-770](#din-770) | 13/11/2023 | Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025 | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-771](#din-771) | 13/11/2023 | R900-03. listOfMPANSOnsite should be listOfMPANSOnSite | Interim Release 7 | ECS-CommonBlocks (inline) |
| [DIN-772](#din-772) | 13/11/2023 | Swagger incorrect for IF-043 | Interim Release 5.2 |  |
| [DIN-773](#din-773) | 13/11/2023 | Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025 | Interim Release 5.2 |  |
| [DIN-777](#din-777) | 16/11/2023 | IF-001-ChangeOfSupplier required fields on CommonBlocks are incorrect | Interim Release 5.2 |  |
| [DIN-778](#din-778) | 17/11/2023 | Fix enumeration on the PUB domain for the following PUBs; PUB-004, PUB-019, PUB-020, PUB-040 and PUB-050 in DT-983. Same IF's added for DT-000. | Interim Release 2.3 |  |
| [DIN-781](#din-781) | 21/11/2023 | Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength | Interim Release 2.3 |  |
| [DIN-782](#din-782) | 21/11/2023 | SchemaBug - DipMessage.payload is not a required property | Interim Release 2.3 |  |
| [DIN-783](#din-783) | 21/11/2023 | Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength | Interim Release 5.2 |  |
| [DIN-784](#din-784) | 21/11/2023 | SchemaBug - DipMessage.payload is not a required property | Interim Release 5.2 |  |
| [DIN-785](#din-785) | 21/11/2023 | IF-001-ChangeOfSupplier required fields on CommonBlocks are incorrect | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-788](#din-788) | 22/11/2023 | Reconnection of MPAN (provided that CSS DeRegistration has not completed) | Interim Release 7 | DataCatalogue (inline); Interfaces-EventCodes (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline) |
| [DIN-789](#din-789) | 22/11/2023 | Floating Point number regexes | Interim Release 2.3 |  |
| [DIN-790](#din-790) | 22/11/2023 | Number regex - DI-123 | Interim Release 2.3 |  |
| [DIN-791](#din-791) | 22/11/2023 | Number regex - DI-123 | Interim Release 5.2 |  |
| [DIN-792](#din-792) | 22/11/2023 | Number regex - DI-123 | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline) |
| [DIN-797](#din-797) | 24/11/2023 | Capitalisation in Swagger | Interim Release 2.3 | SubmitEvents 1.7 |
| [DIN-798](#din-798) | 24/11/2023 | Capitalisation in Swagger | Interim Release 5.2 | SubmitEvents 1.7 |
| [DIN-799](#din-799) | 24/11/2023 | Capitalisation in Swagger | Interim Release 7 | SubmitEvents 2.3.1; SubmitEvents 1.7 |
| [DIN-801](#din-801) | 27/11/2023 | ECS Reports Inconsistency with Swagger | Interim Release 7 | ECS-Reports 1.7; ECS-Reports (inline) |
| [DIN-803](#din-803) | 27/11/2023 | Naming standards are inconsistently applied in ECS reports catalogue for nested structures and lists. | Interim Release 7 | ECS-CommonBlocks 1.7 |
| [DIN-805](#din-805) | 29/11/2023 | Examples in swagger incorrectly resolved if have a leading 0 | Interim Release 7 | DataCatalogue 1.7 |
| [DIN-808](#din-808) | 29/11/2023 | IF-007 EnergisationStatusChange/Failure CustomBlocks missing required attribute | Interim Release 5.2 |  |
| [DIN-809](#din-809) | 29/11/2023 | IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute | Interim Release 5.2 |  |
| [DIN-810](#din-810) | 29/11/2023 | IF-004 common block M0 required attribute is missing | Interim Release 5.2 |  |
| [DIN-813](#din-813) | 29/11/2023 | IF-015 incorrect required Custom Block | Interim Release 5.2 |  |
| [DIN-814](#din-814) | 29/11/2023 | IF-045 incorrect name on Custom block | Interim Release 5.2 |  |
| [DIN-815](#din-815) | 29/11/2023 | DI-838-Supplier-Proposed-Consent-Granularity requires a null enum | Interim Release 5.2 |  |
| [DIN-816](#din-816) | 29/11/2023 | IF-001 Custom Block missing addtional properties false attribute | Interim Release 5.2 |  |
| [DIN-818](#din-818) | 29/11/2023 | IF-014 Payload does not implement B900 block correctly to align with IF-021. | Interim Release 5.2 |  |
| [DIN-819](#din-819) | 29/11/2023 | Typo in event code for REP-004 | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-820](#din-820) | 29/11/2023 | IF-041 contains B06465list that uses anyOf when this should be oneOf B064 or B065 to align with DES-138. | Interim Release 5.2 |  |
| [DIN-821](#din-821) | 29/11/2023 | IF-041 contains B064/65 list that uses anyOf when this should be oneOf B064 or B065 to align with DES-138. | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-822](#din-822) | 29/11/2023 | IF-007 EnergisationStatusChange/Failure CustomBlocks missing required attribute | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-823](#din-823) | 29/11/2023 | IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-824](#din-824) | 29/11/2023 | IF-004 common block M0 required attribute is missing | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-825](#din-825) | 29/11/2023 | IF-024 missing required attributes in blocks | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-827](#din-827) | 29/11/2023 | IF-015 incorrect required Custom Block | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-828](#din-828) | 29/11/2023 | IF-045 incorrect name on Custom block | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-829](#din-829) | 29/11/2023 | DI-838 and DI-017 - require an N - No Consent enum | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline) |
| [DIN-830](#din-830) | 29/11/2023 | IF-001 Custom Block missing addtional properties false attribute | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-831](#din-831) | 30/11/2023 | DI-120 Additional Information should be mandatory nullable | Interim Release 5.2 |  |
| [DIN-832](#din-832) | 01/12/2023 | [MeterUpdate]) to be added to data item B039 heading for IF-006 | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-836](#din-836) | 04/12/2023 | New swagger file ErrorCodes to describe MHHS error messages | Interim Release 7 | ResponseCodes 1.7 |
| [DIN-840](#din-840) | 01/12/2023 | [MeterUpdate]) to be added to data item B039 heading for IF-006 | Interim Release 5.2 |  |
| [DIN-842](#din-842) | 06/12/2023 | REP901, Common Block and Compression | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-843](#din-843) | 07/12/2023 | Add RCP0000 to DES138 and Swagger as a valid a response code | Interim Release 7 | ResponseCodes 1.7 |
| [DIN-844](#din-844) | 07/12/2023 | Standardisation of Interfaces within the Smart Data Services | Interim Release 7 | DataTypes 1.7; DataTypes (inline); Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline); SubmitEvents 1.7; SubmitEvents (inline) |
| [DIN-845](#din-845) | 12/12/2023 | REP900 “List of MPANs” field should be mandatory | Interim Release 7 | DataCatalogue 1.8.1; DataCatalogue 1.7; DataCatalogue (inline); ECS-CommonBlocks 1.7; ECS-CommonBlocks (inline) |
| [DIN-846](#din-846) | 13/12/2023 | B050 consumptionComponentClassID property inconsistency between ECS reports catalogue and Swagger | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline) |
| [DIN-849](#din-849) | 14/12/2023 | Change B099 to be a single block rather than a list in IF-035 | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-853](#din-853) | 14/12/2023 | Addition of new RetroSpective Date Validation Rules following DRG Review & Sign Off | Interim Release 7 | ECS-CommonBlocks 1.7.1; ECS-Reports 1.7.1 |
| [DIN-854](#din-854) | 15/12/2023 | DI-085 GUID definition | Interim Release 7 | DataCatalogue 1.7 |
| [DIN-857](#din-857) | 18/12/2023 | Ensure all enumerated types have obfuscated values (where needed) (IR 5.3 Release) | Interim Release 5.3 |  |
| [DIN-858](#din-858) | 18/12/2023 | Ensure all enumerated types have obfuscated values (where needed) (IR 7 Release) | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline) |
| [DIN-859](#din-859) | 20/12/2023 | REP900 invoice | Interim Release 7 | ECS-CommonBlocks 1.7; ECS-CommonBlocks (inline); ECS-Reports 1.7; ECS-Reports (inline) |
| [DIN-860](#din-860) | 21/12/2023 | Clarification on Webhook callback responses | Interim Release 5.3 |  |
| [DIN-861](#din-861) | 21/12/2023 | Clarification on Webhook callback responses | Interim Release 7 | SubmitEvents 2.3.1; SubmitEvents 1.7 |
| [DIN-862](#din-862) | 02/01/2024 | REP901 missing event code | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-864](#din-864) | 08/01/2024 | CR024 - Update of two data items | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline) |
| [DIN-866](#din-866) | 16/01/2024 | DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD | Interim Release 7 | DataCatalogue 1.7; DataCatalogue (inline) |
| [DIN-870](#din-870) | 17/01/2024 | IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138 | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-871](#din-871) | 17/01/2024 | Changes to E2E SA doc & Swagger for replay message version support | Interim Release 7 | SubmitEvents 1.7 |
| [DIN-874](#din-874) | 23/01/2024 | Consent Granularity not nullable and N - no consent | Interim Release 5.4 | DataCatalogue (inline) |
| [DIN-875](#din-875) | 23/01/2024 | Swagger objects and descriptions are missing | Interim Release 8 | ECS-CommonBlocks 1.8; ECS-CommonBlocks (inline); RealCommonBlocks 1.8 |
| [DIN-878](#din-878) | 17/01/2024 | IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138 | Interim Release 5.4 |  |
| [DIN-879](#din-879) | 14/12/2023 | Change B099 to be a single block rather than a list in IF-035 | Interim Release 5.4 |  |
| [DIN-880](#din-880) | 24/01/2024 | DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD | Interim Release 5.4 |  |
| [DIN-881](#din-881) | 24/01/2024 | IF-024 missing required attributes in blocks | Interim Release 5.4 |  |
| [DIN-882](#din-882) | 24/01/2024 | New swagger file ErrorCodes to describe MHHS error messages and updates to error messages in DES138 | Interim Release 5.4 |  |
| [DIN-886](#din-886) | 26/01/2024 | Addition of 905 existing meter listing block to all events in IF-006 | Interim Release 7 | Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline) |
| [DIN-887](#din-887) | 26/01/2024 | Addition of 905 existing meter listing block to all events in IF-006 | Interim Release 5.4 |  |
| [DIN-888](#din-888) | 29/01/2024 | Property "type: object" missing from IF-024 variants in Swagger | Interim Release 7 | Interfaces-EventCodes 1.7 |
| [DIN-889](#din-889) | 29/01/2024 | Property "type: object" missing from IF-024 variants in Swagger | Interim Release 5.4 |  |
| [DIN-892](#din-892) | 31/01/2024 | Message Versioning Support: Create DIPMessage variant for egress | Interim Release 8 | SubmitEvents 1.8; SubmitEvents (inline) |
| [DIN-893](#din-893) | 31/01/2024 | Regex for GSP Correction factor | Interim Release 7.1 | DataTypes 1.7.1; DataTypes (inline) |
| [DIN-894](#din-894) | 31/01/2024 | DI-123-SSC is nullable in IR7, needs to be the same in IR5.x | Interim Release 5.4 |  |
| [DIN-897](#din-897) | 06/02/2024 | IF-001 Change Of Supplier s0 block needs to mandatory | Interim Release 7.1 | Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline) |
| [DIN-898](#din-898) | 07/02/2024 | REP-003 fields - Clarification Request | Interim Release 7.1 | ECS-Reports 1.7.1 |
| [DIN-904](#din-904) | 12/02/2024 | Missing parameters in webhook callback | Interim Release 5.5 |  |
| [DIN-905](#din-905) | 14/02/2024 | B033 block meterManufacturer IR7 | Interim Release 7.1 | RealCommonBlocks 1.7.1; RealCommonBlocks (inline) |
| [DIN-906](#din-906) | 14/02/2024 | Add MPO Encrypted header parameter to callback | Interim Release 5.5 |  |
| [DIN-907](#din-907) | 14/02/2024 | Response codes on delete operations | Interim Release 5.5 |  |
| [DIN-912](#din-912) | 15/06/2024 | Incorrect 1.7 reference in 1.5.4 swagger | Interim Release 5.4 |  |
| [DIN-915](#din-915) | 19/02/2024 | Missing swagger updates to align with DIN-801 - ECS reports REP006 | Interim Release 7.1 | DataCatalogue 1.7.1 |
| [DIN-919](#din-919) | 22/02/2024 | Reverse Migration - IF003 missing supplier fields | Interim Release 7.1 | Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline) |
| [DIN-922](#din-922) | 22/02/2024 | IF-014 CustomBlock Required list needs updating | Interim Release 7.1 | Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline) |
| [DIN-924](#din-924) | 12/02/2024 | Missing parameters in webhook callback | Interim Release 7.1 | SubmitEvents 1.7.1 |
| [DIN-925](#din-925) | 14/02/2024 | Add MPO Encrypted header parameter to callback | Interim Release 7.1 | SubmitEvents 1.7.1 |
| [DIN-926](#din-926) | 14/02/2024 | Response codes on delete operations | Interim Release 7.1 | SubmitEvents 1.7.1 |
| [DIN-927](#din-927) | 23/02/2024 | IF-037 mandatory block for [DS\|MS]DeAppUpdate event codes | Interim Release 5.5 |  |
| [DIN-928](#din-928) | 23/02/2024 | IF-037 mandatory block for [DS\|MS]DeAppUpdate event codes | Interim Release 7.1 | Interfaces-EventCodes 1.7.1 |
| [DIN-930](#din-930) | 26/02/2024 | Clarification of response codes that need an associated response body in Swagger | Interim Release 5.5 |  |
| [DIN-931](#din-931) | 26/02/2024 | Clarification of response codes that need an associated response body in Swagger | Interim Release 7.1 | SubmitEvents 1.7.1 |
| [DIN-941](#din-941) | 11/10/2023 | Update to DI-122 Profile Class to min length of 1, max length of 2 | Interim Release 7.1 | DataCatalogue 1.7.1; DataCatalogue (inline) |
| [DIN-942](#din-942) | 05/03/2024 | Errors in REP-901 in Swagger | Interim Release 7.2 | ECS-CommonBlocks 1.8; SubmitEvents 1.8 |
| [DIN-947](#din-947) | 13/03/2024 | Changes to Swagger to support Implementation of JSON Error Checking End Points. | Interim Release 7.2 | SubmitEvents 1.8 |
| [DIN-957](#din-957) | 21/03/2024 | Update swagger in IF-005 | Interim Release 5.5 |  |
| [DIN-959](#din-959) | 21/03/2024 | Errors in REP-901 in Swagger | Interim Release 8 | ECS-CommonBlocks 1.8; ECS-CommonBlocks (inline); SubmitEvents 1.8 |
| [DIN-960](#din-960) | 21/03/2024 | Changes to Swagger to support Implementation of JSON Error Checking End Points. | Interim Release 8 | SubmitEvents 1.8 |
| [DIN-961](#din-961) | 22/03/2024 | Update Environment list to reflect those being delivered by Avanade | Interim Release 5.5 |  |
| [DIN-962](#din-962) | 25/03/2024 | Make MPAN optional on replay/requeue | Interim Release 8.1 | SubmitEvents 1.8.1 |
| [DIN-963](#din-963) | 21/03/2024 | Update swagger in IF-005 | Interim Release 7.2 | Interfaces-EventCodes 1.8; SubmitEvents 1.8 |
| [DIN-964](#din-964) | 21/03/2024 | Update swagger in IF-005 | Interim Release 8 | Interfaces-EventCodes 1.8; Interfaces-EventCodes (inline); SubmitEvents 1.8 |
| [DIN-965](#din-965) | 22/03/2024 | Update Environment list to include SITB | Interim Release 7.2 | DataTypes 1.8; SubmitEvents 1.8 |
| [DIN-974](#din-974) | 02/04/2024 | Align webhookresponse on /statusmessage to /dip-channel | Interim Release 8.1 | SubmitEvents 2.3.1; SubmitEvents 1.8.1; SubmitEvents 1.8; SubmitEvents (inline) |
| [DIN-977](#din-977) | 05/04/2024 | Update PROD to PRD in Environment Tag List | Interim Release 8.1 | DataTypes 1.8.1 |
| [DIN-988](#din-988) | 15/04/2024 | Migration design alignment | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8.1 |
| [DIN-989](#din-989) | 15/04/2024 | DI-596-Charge-Type - CAPAC duplicated in Enum | Interim Release 8.1 | DataCatalogue (inline) |
| [DIN-992](#din-992) | 17/04/2024 | IF-016-ActivePowerRejected required incorrect | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8 |
| [DIN-995](#din-995) | 18/04/2024 | Correlation ID removed from IF-037 AppUpdate events | Interim Release 8.1 |  |
| [DIN-1007](#din-1007) | 22/04/2024 | Change request body on Validation Endpoints | Interim Release 7.3 | SubmitEvents 1.8.1; SubmitEvents 1.8 |
| [DIN-1012](#din-1012) | 02/04/2024 | Align webhookresponse on /statusmessage to /dip-channel | Interim Release 7.3 | SubmitEvents 1.8.1; SubmitEvents 1.8 |
| [DIN-1014](#din-1014) | 17/04/2024 | IF-016-ActivePowerRejected required incorrect | Interim Release 7.3 | Interfaces-EventCodes 1.8.1; SubmitEvents 1.8 |
| [DIN-1016](#din-1016) | 24/04/2024 | REP002 & REP002B require update | Interim Release 7.3 | ECS-Reports 1.8.1; SubmitEvents 1.8 |
| [DIN-1017](#din-1017) | 24/04/2024 | REP002 & REP002B require update | Interim Release 8.1 | ECS-Reports 1.8.1; ECS-Reports (inline); SubmitEvents 1.8 |
| [DIN-1018](#din-1018) | 22/04/2024 | Change request body on Validation Endpoints | Interim Release 8.1 | SubmitEvents 1.8.1; SubmitEvents 1.8 |
| [DIN-1020](#din-1020) | 25/04/2024 | Queries from REC RTS which relate to either DES138 or ERI110B | Interim Release 8.1 | ECS-CommonBlocks 1.8.1; ECS-CommonBlocks (inline) |
| [DIN-1024](#din-1024) | 26/04/2024 | Use of Min items =1 to stop arrays with zero items | Interim Release 8.1 | DataCatalogue 1.8.1; DataCatalogue (inline); DataTypes 1.8.1; DataTypes (inline); RealCommonBlocks 1.8.1; RealCommonBlocks (inline) |
| [DIN-1029](#din-1029) | 30/04/2024 | Make B032 block mandatory for [SSCandProfileClass] event in IF-025 and IF-026 | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline) |
| [DIN-1030](#din-1030) | 30/04/2024 | IF037 DSDeApp CustomBlock requires B002 block | Interim Release 7.3 | Interfaces-EventCodes 1.8.1; SubmitEvents 1.8 |
| [DIN-1031](#din-1031) | 01/05/2024 | Inconsistencies between E2E & Swagger defn of Status Messages | Interim Release 8.1 | DataTypes 1.8.1; DataTypes (inline); SubmitEvents 1.8.1; SubmitEvents (inline) |
| [DIN-1032](#din-1032) | 01/05/2024 | DI-103-Configurable-Register-ID need to be alpahnumeric | Interim Release 8.1 | DataCatalogue 1.8.1; DataCatalogue (inline) |
| [DIN-1035](#din-1035) | 30/04/2024 | IF037 DSDeApp CustomBlock requires B002 block | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8 |
| [DIN-1036](#din-1036) | 09/05/2024 | DI-432-Period-Metering-System-Metered-Data requires clarification | Interim Release 8.1 | DataCatalogue 1.8.1; DataCatalogue (inline) |
| [DIN-1037](#din-1037) | 10/05/2024 | REP900 Changes | Interim Release 8.1 | DataCatalogue 1.8.1; ECS-CommonBlocks 1.8.1; ECS-CommonBlocks (inline); ECS-Reports 1.8.1; ECS-Reports (inline) |
| [DIN-1040](#din-1040) | 15/05/2024 | Migration Deisgn: Missing B095 block in IF-003-MSDeAppRM & missing B096 block in IF-003-DSDeAppRM | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline) |
| [DIN-1041](#din-1041) | 16/05/2024 | Alignment of DES138 to message version numbers | Interim Release 8.1 | Interfaces-EventCodes 1.8.1 |
| [DIN-1044](#din-1044) | 23/05/2024 | IF-009-MPANReconnection has incorrect event code | Interim Release 8.1 | Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline) |
| [DIN-1047](#din-1047) | 04/06/2024 | Additional value of U for Energisation Status used during Migration | Interim Release 8.1 | DataCatalogue 1.8.1; DataCatalogue (inline) |
| [DIN-1055](#din-1055) | 12/06/2024 | IF-006 S0 block missing required properties | Interim Release 8.2 | Interfaces-EventCodes 1.8.2 |
| [DIN-1056](#din-1056) | 26/06/2024 | R900-04 block remove LDSOBillingSiteID from required list | Interim Release 8.2 | ECS-CommonBlocks 1.8.2; ECS-CommonBlocks (inline) |
| [DIN-1068](#din-1068) | 12/07/2024 | Make the elements of the CommonBlock.S0 mandatory | Interim Release 8.2 | Interfaces-EventCodes 1.8.2 |
| [DIN-1072](#din-1072) | 22/07/2024 | Domestic Premise Indicator Data Type (ISD and DI-031 Data Items) | Interim Release 8.2 | DataCatalogue 1.8.2; DataCatalogue (inline) |
| [DIN-1077](#din-1077) | 30/07/2024 | Missing 'II' value in the enumerated field for Di-160 | Interim Release 8.2 | DataCatalogue 1.8.2 |
| [DIN-1106](#din-1106) | 14/08/2024 | B907 Block requires mandatroy properties | Interim Release 8.2 | RealCommonBlocks 1.8.2 |
| [DIN-1113](#din-1113) | 03/09/2024 | REP-901 Error in the swagger Regex pattern | Interim Release 8.3 | DataTypes 1.8.3; DataTypes (inline) |
| [DIN-1114](#din-1114) | 03/09/2024 | Clarification On Boolean definitions | Interim Release 8.3 | DataCatalogue 1.8.3 |
| [DIN-1115](#din-1115) | 03/09/2024 | DI-988 Replay Indicator Amend to Mandatory No Nulls to align with DIN-1114 | Interim Release 8.3 | DataCatalogue 1.8.3 |
| [DIN-1119](#din-1119) | 06/09/2024 | GSP Group ID & LDSOBillingSiteID should be mandated for the R900-03 block | Interim Release 8.3 | ECS-CommonBlocks 1.8.3; ECS-CommonBlocks (inline) |
| [DIN-1120](#din-1120) | 09/09/2024 | Duplicate DT033 | Interim Release 8.3 | DataCatalogue 1.8.3; DataTypes 1.8.3 |
| [DIN-1123](#din-1123) | 13/09/2024 | Removal of Obfuscation for IF-035 [IMS-SendMTD] in DI-800 | Interim Release 8.3 | DataCatalogue 1.8.3; DataCatalogue (inline) |

## Details

<a id="din-213"></a>

### DIN-213: (no title in the log)

**Raised:** 01/02/2023 &middot; **Release:** Interim Release 1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** JSON,YAML &middot; **Related:** DI-141 &middot; **Cited in specs:** -

**Issue (as notified)**

Data item 997 in S1 common block is senderId in swagger hub, but senderDIPID in data catalogue

**Proposed solution**

Update swagger to reflect senderDIPID to align to data catalague

<a id="din-225"></a>

### DIN-225: (no title in the log)

**Raised:** 01/02/2023 &middot; **Release:** Interim Release 1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Related:** DI-153 &middot; **Cited in specs:** -

**Issue (as notified)**

DI-849 CSS Registration Request Id does not have a YAML name in the interface catalogue<br>
In the swagger hub, the corresponding name is CSSSwitchID which is misspelt

**Proposed solution**

Updated Data Catalogue to CSSRegistrationRequestID, Swagger to follow

<a id="din-250"></a>

### DIN-250: Participant ID 10 digit number

**Raised:** 06/04/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-E2E001 Solution Architecture MHHSP-DES138-Interface Catalogue JSON/YAML files &middot; **Cited in specs:** DataTypes (inline)

**Issue (as notified)**

This is related to ticket 3764, to update the Interface Specification to ensure the Participant ID is clearly defined as a 10 digit number [0-9] only, and the examples in the Interface Specification align to this, including where this is used as part of the sender unique reference and the examples shows 11 digits, not 10 digits for Participant ID.

**Proposed solution**

In E2E001 doc<br>
Section 4.2.3.2<br>
Section 4.4.4.2 example code for Sender unique Ref and in Transaction ID<br>
Section 4.5.5.3 as above

DES138 doc<br>
Data Catalogue tab: DI-990 example and DI995 Example<br>
DIP common tabl DI995 example and the example JSON block<br>
(the above easy to change)

ALL the IF tabs the JSON block example the Sender Unique Ref contains Participant ID and in every example its longer than 10.<br>
JSON/YAML Files:<br>
Update JSON examples where Sender Unique Ref and Transaction ID contain a Participant ID example longer than 10.

<a id="din-261"></a>

### DIN-261: Swagger Alignment to DES-138

**Raised:** 20/04/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue JSON/YAML Files &middot; **Cited in specs:** -

**Issue (as notified)**

Swagger definition does not match DES-138 in version 1.0 or 1.1. Configurable Register Reading Date/Time is missing.

**Proposed solution**

Comparison exercise undertaken in swagger 1.2 vs Data Catalogue 5.2.1

<a id="din-262"></a>

### DIN-262: Swagger Alignment to DES-138

**Raised:** 20/04/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** JSON/YAMl Files &middot; **Cited in specs:** -

**Issue (as notified)**

Swagger definition does not match DES-138 in version 1.0 or 1.1. B070 for IF-031 is wrong. It contains the word DIP in the Swagger, which is not included in DES-138.

**Proposed solution**

Comparison exercise undertaken in swagger 1.2 vs Data Catalogue 5.2.1

<a id="din-263"></a>

### DIN-263: Swagger Alignment to DES-138

**Raised:** 21/04/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** JSON/YAMl Files &middot; **Cited in specs:** -

**Issue (as notified)**

Swagger definition does not match DES-138 in version 1.0 or 1.1. DI-122-Profile-Class is defined as an integer, but in DES138 it is defined as a string length 2. Needs to be updated in the Swagger.

**Proposed solution**

Swagger and Data Catalogue aligned to String 2 for DI-122

<a id="din-267"></a>

### DIN-267: RegX Validation Issue

**Raised:** 02/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** JSON/YAMl Files &middot; **Cited in specs:** -

**Issue (as notified)**

RegExpression on the DI-148-Annual-Consumption use of DT-016-Decimal-9-3 in the 1.1 swagger spec. This needs to be updated to align with DES-138 example of 123456789.123. Regex should be ^-?[0-9]\\d{8}(\\.\\d{3})?$ instead of ^-?[0-9]\\d{7}(\\.\\d{3})?$

**Proposed solution**

Swagger v1.2 has been updated accordingly

<a id="din-269"></a>

### DIN-269: Swagger Alignment to DES-138

**Raised:** 03/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

We have also realised that there are a large number of discrepancies for each interface between the data item name in Swagger vs the YAML name in the Interface Catalogue<br>
Examples are:-<br>
Spelling mistakes - Nominated vs Nominared / Prosposed vs Proposed / PremisesIndicator vs PremiseIndicator<br>
Capitalisation – Id vs ID<br>
Abbreviations – eg Eff or Effective / MS or Metering System / trad vs traditional<br>
Inconsistent labelling – eg Proposed vs Prospective / Consent vs Consent Granularity

**Proposed solution**

Updated inconsistencies in the Interface 01-Data Catalogue and Swagger.

Examples are:-<br>
Spelling mistakes - Nominated vs Nominared / Prosposed vs Proposed / PremisesIndicator vs PremiseIndicator<br>
Capitalisation – Id vs ID<br>
Abbreviations – eg Eff or Effective / MS or Metering System / trad vs traditional<br>
Inconsistent labelling – eg Proposed vs Prospective / Consent vs Consent Granularity

<a id="din-271"></a>

### DIN-271: Swagger Alignment to DES-138

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

S0 and S1 is Mandatory in DES-138 v5.1.1, but is not marked as mandatory in the Swagger 1.1. Swagger needs to be updated to align with DES-138.

**Proposed solution**

Swagger 1.2 updated so all SO and S1 blocks are mandatory as per DES-138

<a id="din-273"></a>

### DIN-273: New MSN Data Type

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

MHHS Data Type (DT-029) - for Meter ID / Serial number for DI-053, DI-056 and DI-060 added to DES138 01-Data Catalogue, Swagger updated.

**Proposed solution**

New Data Type created in Swagger v1.2

<a id="din-274"></a>

### DIN-274: Swagger Alignment to DES-138

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

Missing YAML in DES-138 - DI-073, DI-074, DI-080, DI-111, DI-112, DI-190-194, DI-300, DI-021, DI-022, DI-060, DI-076

**Proposed solution**

Missing YAML names for Data Items confirmed and added to 01 - Data Catalogue<br>
Note:All DI's upsated except DI-076 has not required a changed. Other DI chnages not listed are picked up as part of DIN261

<a id="din-275"></a>

### DIN-275: Swagger Alignment to DES-138

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

DI-093 / DI-120 - Data length 2,000 not 200.

**Proposed solution**

All additional info data items set to len 2000 in Swagger v1.2, DES138 DI-093/120 length updated in 01-Data Catalogue

<a id="din-276"></a>

### DIN-276: Data Classifications

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

MHHS Data Classification - ensure all columns are populated for Public and Restricted ie, MPAN & Address (removall all NULLS).

**Proposed solution**

Data Classifications added in v5.2.1 where previously there was no entry ( Column I in the Data Catalogue )

<a id="din-277"></a>

### DIN-277: Data Owners in Data Catalouge

**Raised:** 10/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

MHHS Data Owner - where there are NULL's, this should be updated so all columns provide an owner, mark as N/A (remove all NULLS).

**Proposed solution**

Metering Service added as Authoritative Source and MHHS Owner in v5.2.1 of DES138 Data Catalogue for DI-190 to DI-195. Previously there was no entry.

<a id="din-283"></a>

### DIN-283: ID Capitalisation

**Raised:** 16/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

ID should be capitalised in all places in the Swagger.

**Proposed solution**

All JSON names now have capitalised ID fields for Swagger 1.2.

<a id="din-308"></a>

### DIN-308: S0 Block required property

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

Add required property to all the S0 blocks in the interface definition

**Proposed solution**

Update made to Swagger for all Interfaces to mark 3 fields in the S0 block as mandatory.

<a id="din-309"></a>

### DIN-309: Swagger Alignment to DES-138

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

Define Transaction ID (DI-990) with no Min Length to align with DES-138. This is DT-014.

**Proposed solution**

Update made to Swagger to align with DES-138 (DIP Transaction ID min length removed)

<a id="din-311"></a>

### DIN-311: Swagger Alignment to DES-138

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

DI-985 / DI987 both String 60. Swagger Min and Max Lengths aligned

**Proposed solution**

Updates made to DES-138 for Length alignment to 60. Updates to Swagger to remove min length for DI-985 and DI-987.

<a id="din-313"></a>

### DIN-313: Swagger Alignment to DES-138

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

S1 - Sender Timestamp updated correctly (from sent timestamp) in Swagger to align with DES-138

**Proposed solution**

Update made to Swagger to align with DES-138 (renamed to Sender Timestamp)

<a id="din-314"></a>

### DIN-314: Swagger Alignment to DES-138

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

D0 - Publication ID Min Length updated in Swagger 1.2 to be 6 to align with DES-138 (rather than 7)

**Proposed solution**

Update made to Swagger to align with DES-138 (Publication ID Min Length now 7, not 6)

<a id="din-315"></a>

### DIN-315: Swagger Alignment to DES-138

**Raised:** 23/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

D0 - DIP Correlation ID should have no min length to align with DES-138 (rather than min length of 1)

**Proposed solution**

Update made to Swagger to align with DES-138 (DIP Correlation ID has no min length)

<a id="din-319"></a>

### DIN-319: Swagger Alignment to DES-138

**Raised:** 24/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

S0 - EventCode to marked as required to align with DES-138

**Proposed solution**

Update made to Swagger to align with DES-138 (Event Code marked as required)

<a id="din-322"></a>

### DIN-322: Swagger Alignment to DES-138

**Raised:** 24/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

B002 - Incoming Supplier MPID - Swagger aligned to DES-138 for min / max lengths

**Proposed solution**

Update made to Swagger to align with DES-138 (Incoming supplier MPIDs min / max lengths updated)

<a id="din-323"></a>

### DIN-323: Swagger Alignment to DES-138

**Raised:** 24/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

B003 - Ougoing Supplier MPID - Swagger aligned to DES-138 for min / max lengths

**Proposed solution**

Update made to Swagger to align with DES-138 (Outgoing supplier MPIDs min / max lengths updated)

<a id="din-337"></a>

### DIN-337: Swagger alignment to DES-138

**Raised:** 26/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

R0 - Response Message Min length updated to align with DES-138

**Proposed solution**

Updated R0 - Response in Swagger to align with DES-138

<a id="din-344"></a>

### DIN-344: Swagger Alignment to DES-138

**Raised:** 26/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-001 - B005 Custom Block update Swagger to align with DES-138. Current Metering Service MPID Length removed.

**Proposed solution**

Updated Swagger to align with DES-138. Current Metering Service MPID Length removed.

<a id="din-345"></a>

### DIN-345: Swagger Alignment to DES-138

**Raised:** 26/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-001 - B024 Custom Block update Swagger to align with DES-138. DUOS Min Length removed.

**Proposed solution**

Updated Swagger to align with DES-138. DUOS Min Length removed.

<a id="din-347"></a>

### DIN-347: Swagger Alignment to DES-138

**Raised:** 26/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-001 - B035 Custom Block - update Swagger to align with DES-138. Remove min length.

**Proposed solution**

Updated Swagger to align with DES-138

<a id="din-348"></a>

### DIN-348: IF002 correction

**Raised:** 26/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-002 - B074 Custom Block. Clarification on DI-091. DES-138 says this is 1 digit to the left of the decimal point. Swagger says 5 to 6. DES-138 to be updated to the correct value.

**Proposed solution**

Updated Swagger to be an Integer (1), Min of 1, Max of 1, example of 5. This now aligns with DES-138.

<a id="din-350"></a>

### DIN-350: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

Align IF-005 B033 to align Swagger with DES-138 (Postcode removal, mandatory modified meter id)

**Proposed solution**

Updated Swagger to align with DES-138 (Postcode removal, mandatory modified meter id)

<a id="din-351"></a>

### DIN-351: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

Align IF-033 B071 to align Swagger with DES-138

**Proposed solution**

Updated Swagger to align with DES-138

<a id="din-353"></a>

### DIN-353: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

Align IF-033 B032 to align Swagger with DES-138 (SSC Min Length should be 4)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated SSC Min Length to be 4)

<a id="din-356"></a>

### DIN-356: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

IF-027 B073 - update Swagger to align with DES-138 (consumptionAmendmentSupplierReference max length)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated consumptionAmendmentSupplierReference max length)

<a id="din-357"></a>

### DIN-357: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** RealCommonBlocks (inline)

**Issue (as notified)**

IF-027 B902 - update Swagger to align with DES-138 (supplierConsumptionAmendmentRequests typo update)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated supplierConsumptionAmendmentRequests - remove typo)

<a id="din-358"></a>

### DIN-358: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-034 B070 - update Swagger to align with DES-138 (contractReferenceMeteringService max length 10)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated contractReferenceMeteringService max length 10)

<a id="din-364"></a>

### DIN-364: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-035 - B066 - mark as mandatory in Swagger as per DES-138

**Proposed solution**

Updated Swagger to align with DES-138 (Updated so B066 is a mandatory for IF-035 custom block)

<a id="din-365"></a>

### DIN-365: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

IF-004 - B093 - update Swagger to align with DES-138 (min Length on commsHubGUID / GPF-GAS-GUID)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated min Length on commsHubGUID / GPF-GAS-GUID)

<a id="din-366"></a>

### DIN-366: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-025 - B032 custom block - SSC add min length to align with Swagger

**Proposed solution**

Updated Swagger to align with DES-138 (Updated B032 custom block - SSC add min length to align with Swagger)

<a id="din-367"></a>

### DIN-367: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

IF-025 - B032 Profile Class - updated Swagger to be a String to align with DES-138

**Proposed solution**

Updated Swagger to align with DES-138 (Updated B032 Profile Class Swagger to be a String to align with DES-138)

<a id="din-368"></a>

### DIN-368: Swagger Alignment to DES-138

**Raised:** 30/05/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 and JSON/YAML &middot; **Cited in specs:** -

**Issue (as notified)**

IF-013 - B049 updated Swagger to align with DES-138 (run Number optional)

**Proposed solution**

Updated Swagger to align with DES-138 (Updated B049 Swagger to align with DES-138 (run Number now optional)

<a id="din-374"></a>

### DIN-374: Message Replay & Requeue functionality

**Raised:** 02/06/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001, Swagger 1.2 and associated JSON/YAML documents &middot; **Cited in specs:** -

**Issue (as notified)**

Message replay and requeue functionality needs to be added to the DIP API interfaces, which requires changes to the Swagger / YAML definitions. Detail is required in the E2E design documentation to explain how the message replay and requeue functionality will work.

**Proposed solution**

Updates to the E2E001 design document to provide detail on how the replay and requeue will work. There are updates to Swagger to support new interfaces for /dip-channel/{id}/replay and requeue respectively. There is also a new MessageRequest Schema that is used to pass data into both of these interfaces. To support these changes, section 4.8 has been updated in the E2E001.

<a id="din-375"></a>

### DIN-375: Interface webhook configuration

**Raised:** 02/06/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001, Swagger 1.2 and associated JSON/YAML documents &middot; **Cited in specs:** -

**Issue (as notified)**

Updates require to the pubconfig and webhook config to support per interface webhook configuration, alongside changes to support definition of recipient ID and role ID.

**Proposed solution**

Updates to the E2E001 design document to provide detail on how the webhook configuration will work, with information related to specific interface changes. There are updates to Swagger to support new interfaces for /dip-channel/{id}/pubconfig (POST and DELETE) respectively to support changes defined in the E2E001 (Section 4.5 and 4.5.1 and 4.5.2have been updated to provide more clarity / information).

<a id="din-410"></a>

### DIN-410: DI-487 definition incorrect for REP-002 on Swagger

**Raised:** 14/06/2023 &middot; **Release:** Interim Release 2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2 &middot; **Related:** DI-487 &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

DI-487 energised MPANs is defined as an Integer in the Interface Specification, yet is defined as a String in Swagger.

**Proposed solution**

DI-487 updated in Swagger 1.2 to align with Interface specification for REP-002

<a id="din-447"></a>

### DIN-447: Conditional Mandatory not applied in Swagger correctly

**Raised:** 21/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-041-CustomBlock: The field B065List is stated as optional in the comments, but the API schema does not reflect this. This field that is conditionally optional in DES-138, but this is not defined as such in Swagger ie, OneOf, AnyOf. This needs to be updated in Swagger to align correctly.

**Proposed solution**

In Swagger 1.3, updated IF-041-CustomBlock: The field B065List and B064List will be either / or as they are defined as conditionally mandatory in DES-138. This uses AnyOf notation in Swagger.

<a id="din-448"></a>

### DIN-448: Mandatory fields not applied correctly in S1 block

**Raised:** 21/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** RealCommonBlocks (inline)

**Issue (as notified)**

S1 Common Block: The 'properties' and 'required' sections of the API schema for the S1 common block have conflicting information. The 'properties' section includes fields like senderTimestamp and senderRoleID, while the 'required' section lists sentTimestamp and senderRole.

**Proposed solution**

Updated Swagger 1.3 to align properties and required sections so that fields are called senderTimestamp and senderRoleID.

<a id="din-456"></a>

### DIN-456: Swagger Correction - DI-844

**Raised:** 23/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** -

**Issue (as notified)**

Corrected x2 invalid referenced to "AssignedMRDRequestEffectiveFromDate" should have been "AssignedMRDEffectiveFromDate" in Block 066

**Proposed solution:** as the issue description above.

<a id="din-460"></a>

### DIN-460: PIF-019 structure & Principle -&gt; Principal

**Raised:** 26/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue Swagger 1.3 &middot; **Cited in specs:** -

**Issue (as notified)**

Also, in the relationships between MPANs, the ‘main’ one is the ‘Principal’ one – not the ‘Principle’.

This will be embarrassing if left uncorrected. It is still in v5.1.2 in IF-019, and it is in many other places. If there is a chance of correction, please take it.

**Proposed solution**

Spelling mistake corrected in Data Catalogue, IF-019, IF-020. Note YAML name also corrected for DI-073.

<a id="din-461"></a>

### DIN-461: Misalignment between DES-138 and Swagger for DIP Connection Provider ID

**Raised:** 26/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** -

**Issue (as notified)**

In DES-138, In the S1 block, DI-996 (Connection Provider DIP ID) is defined as Optional. But in Swagger, this is defined as mandatory.

**Proposed solution**

Updated Swagger 1.3 so DI-996 in S1 block (Connection Provider DIP ID) is Optional to align with DES-138

<a id="din-463"></a>

### DIN-463: No ability de-register from receiving Status messages in Swagger

**Raised:** 27/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** SubmitEvents 1.3

**Issue (as notified)**

In Swagger, there is a POST method for /statusmessage/config, but there is no DELETE method, so you are unable to delete / de-register for any status messages. Need to update Swagger to ensure this is possible.

**Proposed solution**

Updates made to Swagger 1.3, so there is a DELETE method for /statusmessage/config, so you are now able to delete / de-register for any status messages.

Updated so that all of the Interfaces accept the same 4 security headers required for message signature and validation.

<a id="din-464"></a>

### DIN-464: Clarity required on values expected for /dip-channel/{id} for submitEvents on Swagger

**Raised:** 27/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** SubmitEvents 1.3; SubmitEvents (inline)

**Issue (as notified)**

The {id} in /dip-channel/{id} for submitEvents on Swagger should accepts values that are the same as the enumeration in DI-000 to ensure consistency. At the moment, this is not clear in Swagger or E2E001 design, so this needs to be updated to make this clearer.

**Proposed solution**

Updates made to Swagger 1.3, so there the correct enumerations / values are available to align with values in DI-000 to ensure consistency and avoid any ambiguity between interfaces and reports.

Updated to remove PublicationConfig and RestConfig in favour of a single config WebhookConfig.

<a id="din-471"></a>

### DIN-471: Update to REP-003 in ERI011B - ECS Reports External

**Raised:** 30/06/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ERI021 -ECS Reports External Swagger 1.3 &middot; **Cited in specs:** ECS-CommonBlocks (inline)

**Issue (as notified)**

R019 parent should be R017 in the ECS Reports External and Swagger

**Proposed solution**

Updated R019 parent to R017 for REP-003 in ERI011B - ECS Reports External. Swagger v1.3 updated to align with changes within ECS reports artefact.

<a id="din-476"></a>

### DIN-476: Inconsistency between enum fields and nullable definition

**Raised:** 03/07/2023 &middot; **Release:** Interim Release 3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.3 &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

Looking at DIP Interfaces Swagger 1.1 (also 1.2 + 1.3), the enum typed fields that are nullable may not comply with OpenAPI specification (for 3.0.x).

The topic around enum fields with nullable: true has been clarified/answered by OAS project (amended in spec version 3.0.3 in 2021):<br>
(Reference: https://github.com/OAI/OpenAPI-Specification/blob/main/proposals/2019-10-31-Clarify-Nullable.md )

**Proposed solution**

To align with Open API spec clarification at https://github.com/OAI/OpenAPI-Specification/blob/main/proposals/2019-10-31-Clarify-Nullable.md, we have updated all Data Types that are nullable and have an enum to align as follows:

Following discussion, have decided to align with OpenAPI 3.1

DI-076-Estimation-Reason-Code:<br>
description : Used inconjunction with Settlement Period Quality Indicator to explain why data has been estimated<br>
type : string<br>
nullable: true<br>
maxLength : 2<br>
example : '1'<br>
enum:<br>
\- '1' # OptOut<br>
\- '2' # Missing<br>
..<br>
\- '8' # Disconnected<br>
\- '9' # Consumption Amendment<br>
\- '10' # NonSmart<br>
\- null

The Data Types affected / updated as follows:

--- DI-039-Load-Shape-GSP-Group-ID<br>
--- DI-076-Estimation-Reason-Code<br>
--- DI-096-Site-Visit-Check-Code<br>
--- DI-126-Traditional-Fall-Back-Read-Frequency<br>
--- DI-137-IHD-Install-Status<br>
--- DI-150-Annual-Consumption-Quality-Indicator<br>
--- DI-166-Supplier-Consumption-Amendment-Reason-Code

<a id="din-478"></a>

### DIN-478: IF-021 max number of days of consumption data

**Raised:** 03/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES-138 and Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

In the Release 2 version of DES138 a limit was introduced that asked Participants not to submit more than 150 Settlement Days’ worth of data in a single message. The value of 150 was proposed as this meant a single message would realistically be ~600KB in size. We’ve had some queries regarding this value, the proposal is to increase sizing from 150 to 194 day message and the size increases from 600KB to ~780KB for IF-021 message.

ECS will need to validate the message contents. However, rather than letting a ‘large’ IF-021 message traversing though the DIP, the proposal is to limit the IF-021 on ingress to the DIP and a single request will have a limit of 1MB – this will be done at the API level.

**Proposed solution**

Agreed to limit the number of MQ IDs per IF-021 submission to ONE only and limit settlement days to 200. Swagger has been updated to limit the number of MQIDs to 1. Swagger updated to limit the maximum number of Settlement Days to 200.

DES138 also updated to aligned with the above changes for IF-021.

<a id="din-481"></a>

### DIN-481: REP-003 inconsistency between DES-138

**Raised:** 06/07/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Reporting correction<br>
**Artefacts:** "MHHSP - ERI011B - ECS Reports - External v5.2 MHHSP - ERI011A - ECS Reports - Internal v5.2" Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

We have a contradiction between the DT-023 and the swagger spec. As there is an example we will implement based on the example but it looks like the person who wrote the ECS report catalogue used the correct convention.

e.g. on REP-003 we have DT-023 as NUM (16,6). If we follow the convention used in the DIP interface spec, this would translate to 1234567890123456.123456, however the swagger suggests 123456789.123456

Screenshot from REP003 in external ECS reporting catalogue

https://app.swaggerhub.com/domains/MHHSPROGRAMME/DataTypes/1.3#/components/schemas/DT-023-Positive-Decimal-9-6<br>
DT-023-Positive-Decimal-9-6:<br>
description: Number (9,6) format<br>
type: string<br>
pattern : ^[0-9]\\d{8}(\\.\\d{6})?$<br>
example: 123456789.123456

**Proposed solution**

Two new data type references have been created DT-024 and DT-024N. For NUM(16,6) data type within ECS reports/ECS data catalogue replace DT-023/DT-023N with DT-024/DT-024N.

DIN moved to Interim Release 5 due to objection raised pending discussion to clarify solution.

31/08: A reconciliation exercise is being carried out internally of the ECS data catalogue to assess data types. Further work may be required to swagger following the reconciliation.

Reconciliation task has been completed which has resulted in updates to the MHHS Data Types within the ECS Reports data catalogue. MHHS data type references in Swagger have also been updated to align with these changes. An example of how MHHS data types should be interpreted: String 17 should be interpreted as NUM(±9.6) which can be physically represented in this way for a negative number -123456789.123456 or for a positive number it will be 1234567890.123456.<br>
The objection has been removed.

<a id="din-485"></a>

### DIN-485: Unable to identify Recipient on DELETE and some POST methods

**Raised:** 10/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.4 &middot; **Cited in specs:** SubmitEvents 1.4

**Issue (as notified)**

For the DELETE methods in Swagger for StatusMessage and PublicationConfig, need to update the method so you can identify the correct recipientID to be used for the method call. Some frameworks will ignore a body on a DELETE method as being incompatible with the semantics of the DELETE method, and the correct RESTful implementation would be something more along the lines of "DELETE dip-channel/{id}/{role}/pubconfig". Which of course raises the question of whether the POST message should be refactored for consistency.<br>
The issue is more widespread than just the DELETE methods, it also affects some of the POST methods where a recieipent ID is required

**Proposed solution**

Design changes required to Swagger 1.4 to support updates to API endpoints for DELETE API verbs to ensure we are able to remove the correct StatusMessage or PublicationConfig for the appropriate recipient combination. The issue also affects some of the POST methods where a recipient ID is required, e.g webhook config. A standard pattern is proposed where a recipeint id is specified in the path. Updates to section 4.5.1 and 4.7 also made to E2E001 design document to ensure the document provides any clarity required.

<a id="din-487"></a>

### DIN-487: Clarity on schema vs data validation failures, with updated examples.

**Raised:** 11/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

In section 4.4.4.2, there are some examples that incorrectly return a 207 when they have failed schema validation.

**Proposed solution**

In section 4.4.4.2, there are some examples that incorrectly return a 207 when they have failed schema validation. E2E001 section 4.4.4.2 has been updated to illustrate 2 examples. One that returns a 201 Created (2 messages as part of the HTTP Request, both pass validation) and another example that returns a 207 (2 messages part of the HTTP Request, but 1 does not pass validation).

<a id="din-488"></a>

### DIN-488: Correct Reporting Cat vs Swagger

**Raised:** 11/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

Reinstated DI-484 "Settlement Period Duration" and added into R Groups as required

**Proposed solution**

Reinstated DI-484 "Settlement Period Duration" and added into R Groups as required in Swagger 1.4

<a id="din-490"></a>

### DIN-490: Level 1 validation clarity for POST /statusmessage be the same as for POST /dip-channel/{id}

**Raised:** 11/07/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

The E2E001 v3.2 (section 4.4.3) describes how for the Send Messages API, when the DIP performs level 1 validation, if any message in the request fails validation then the entire request is rejected. Section 4.6 Send Status Messages API does not describe the DIP validation for status messages at all. Should validation for POST /statusmessage be the same as for POST /dip-channel/{id}, in that a level 1 validation failure for any message should fail the entire request, or should messages that pass validation be accepted and messages that fail be rejected independently?

**Proposed solution**

This should be consistent across all interfaces in that a schema validation failure for any message should fail the entire request. In the E2E001 design, sections 4.4.3 and 4.6 are to be updated to reflect this / provide the appropriate level of clarity.<br>
This issue affects both the http delete operations. Easy to fix, same fix as the post need to include the webconfigas a parameter

<a id="din-503"></a>

### DIN-503: S1.senderUniqueReference interface component is too small to identify the message interface

**Raised:** 13/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** DES-138-interface catalogue, E2E001 E2E Architecture document and Swagger 1.4 &middot; **Cited in specs:** DataTypes 1.4

**Issue (as notified)**

DES138 and the E2E001 the S1.senderUniqueReference property has a 3 digit component that contains the interfaceID of the message. However since the reporting interfaces reuse the same interface numbers as the standard interfaces, and some reporting interfaces have 4 character interface identifiers, this means this component is not sufficiently large to unambiguously identify which interface a given senderUniqueReference was generated for. This also applies for TransactionID.

**Proposed solution**

Update any Data Items that utilise InterfaceID to align with the enumeration of values defined for DI-000 so that this is unique across all interface / report types. This is for data types SenderUniqueReference (DI-995) and TransactionID (DI-990). This change will require updates in DES-138, E2E001 and Swagger 1.4. In DES-138, DT-014 has been updated to String65 from String60 to support Interface being updated from 3 to 8 to align with DI-000 (so for IF-003, rather than 003 being included in the transactionID / senderUniqueReference, this will be IF003 with no hyphen). In Swagger, DT-014 has been updated to max length 65, with examples updated. E2E001 updated examples for senderUniqueReference and TransactionID to align with the above.

<a id="din-505"></a>

### DIN-505: DUoS Tariff ID to hold values from 1-3 in length

**Raised:** 13/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138-InterfaceCatalogue Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

The DUoS Tariff ID needs to be updated in Swagger and the Interface Catalogue so that it can hold values from 1 to 3 in length in order to align with ISD.

**Proposed solution**

Update DUoS Tariff ID to hold values from 1 to 3 in length in Swagger and Interface Catalogue

<a id="din-510"></a>

### DIN-510: Properties on block B047

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** DES138-InterfaceCatalogue &middot; **Cited in specs:** RealCommonBlocks 1.4

**Issue (as notified)**

The Swagger definition has the properties ‘sp’,’v’,’q’,’e’ and ‘arc’ which matches the items in red. However the data catalogue has different YAML names. YAML Swagger names have to be updated in DES-138 to match the above characters.

**Proposed solution**

This was done to reduce IF-021 content size, but the DES-138 5.4.1 YAML needs to be updated to align with Swagger 1.4 - the YAML names should be as follows

DI-082 ‘sp’ - B052 (IF-022), B047 (IF-021)<br>
DI-147 ’v’ - B047(IF-021, 4, 16)<br>
DI-083 ’q’ - B047 (IF-021, 14, 16)<br>
DI-076 ’e’ - B047 (IF-021, 14, 16)<br>
DI-166 ‘arc’ - B073 (IF-027 / 28)

Swagger 1.4 has been updated to align for the approrpiate blocks above to ensure consistency across the data catalogue.

<a id="din-512"></a>

### DIN-512: Amendments to Swagger and ECS data catalogue REP-002

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4

**Issue (as notified)**

Max length for DI-345 DUoS Tariff Id to be updated in line with ECS data catalogue

**Proposed solution**

Swagger 1.4 updated to ensure DI-345 DUoS Tariff ID aligns with ECS Data Catalogue - max length of string = 3.

<a id="din-513"></a>

### DIN-513: Custom block correction REP-002

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** RealCommonBlocks 1.4

**Issue (as notified)**

Block name to be updated to tariffCharacteristics in Swagger.

**Proposed solution**

Swagger 1.4 updated for REP-002 custom block to fix typo from tarrifCharacteristics to tariffCharacteristics to align with ECS Interface Catalogue

<a id="din-514"></a>

### DIN-514: Amendments to Swagger and ECS data catalogue REP-002a

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4

**Issue (as notified)**

Max length for DI-345 DUoS Tariff Id to be updated in line with ECS data catalogue

**Proposed solution**

Swagger 1.4 updated to ensure DI-345 DUoS Tariff ID aligns with ECS Data Catalogue - max length of string = 3.

<a id="din-515"></a>

### DIN-515: Custom block correction REP-002a

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** RealCommonBlocks 1.4

**Issue (as notified)**

Block name to be updated to tariffCharacteristics in Swagger.

**Proposed solution**

Swagger 1.4 updated for REP-002 custom block to fix typo from tarrifCharacteristics to tariffCharacteristics to align with ECS Interface Catalogue

<a id="din-516"></a>

### DIN-516: Update DI-300 with Minimum value REP-003

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4

**Issue (as notified)**

DI-300 to be updated in swagger with a minimum value of 100 as per ECS data catalogue

**Proposed solution**

DI-300 updated in Swagger 1.4 with a minimum value of 100 as per ECS data catalogue

<a id="din-519"></a>

### DIN-519: Max value change in swagger for DI-496

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Data Interface correction<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4

**Issue (as notified)**

Update Max value to 48 for DI-496 in swagger

**Proposed solution**

DI-496 in Swagger 1.4 updated to have a Max value of 48

<a id="din-530"></a>

### DIN-530: Wrong data item referenced in swagger

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Swagger<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

Wrong data item referenced in R022. Daily Period BM Unit Total Allocated Volume must be changed to BM Unit Allocated Demand Disconnection Volume

**Proposed solution**

Swagger 1.4 has BM Unit Allocated Demand Disconnection Volume (DI-241) in R022

<a id="din-532"></a>

### DIN-532: Wrong data item referenced in swagger

**Raised:** 18/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Swagger<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4; RealCommonBlocks 1.4

**Issue (as notified)**

Wrong data item referenced in R022. settlementPeriodID must be changed to Settlement Period

**Proposed solution**

Updated Swagger 1.4 so that R022 references DI-946 (SettlementPeriod) rather than DI-307 (SettlementPeriodID)

<a id="din-544"></a>

### DIN-544: Level 4 Validation - Multiple response codes

**Raised:** 19/07/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

Unclear from the current E2E design defined in E2E001 for a Level 4 Response code, whether a single transaction with concatenated Response codes be sent back to the DIP for notification to the publisher? Or, would the expectation be that multiple messages be returned with each message quoting the published transaction number? Or, is this at the discretion of the participant? The E2E design should make this clearer, and also provide fleixbility for multiple messages to be returned against the same transaction ID with a response.

**Proposed solution**

This will require updates to the E2E design document to make Level 2 and 4 response code expectations clearer, as well as updated Swagger to allow for an array of messages, help and service tickets to be sent per error, per transaction ID.

<a id="din-546"></a>

### DIN-546: Incorrect data item referenced in swagger- REP004

**Raised:** 20/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Swagger<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

Incorrect data item referened in R026. SettlementPeriod ID must be replaced with Settlement Period (DI-496) in swagger

**Proposed solution**

Updated Swagger 1.4 so that R026 references DI-946 (SettlementPeriod) rather than DI-307 (SettlementPeriodID)

<a id="din-547"></a>

### DIN-547: Missing data item in swagger

**Raised:** 20/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Swagger<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataCatalogue 1.4; RealCommonBlocks 1.4

**Issue (as notified)**

In R026, DI-327 missing from swagger v1.3. Should added and defined as per DT-22

**Proposed solution**

Updated Swagger 1.4 to include DI-327 (Deemed Supplier Take). Updated R026 to include DI-327 and remove DI-325 so this aligns with ECS Data Catalogue.

<a id="din-552"></a>

### DIN-552: UTF-8 Encoding for JSON

**Raised:** 20/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

The E2E001 design document does not specify Encoding for JSON. This needs to be updated to reflect UTF-8 as the JSON Encoding required.

**Proposed solution**

Add UTF-8 as the JSON encoding required in the E2E001 design document, creating a new section 4.2.5.

<a id="din-559"></a>

### DIN-559: Clarification of Appointment Scenario Code (Linked MPANs)

**Raised:** 24/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Clarificarion<br>
**Artefacts:** DES138-InterfaceCatalogue Swagger 1.4 &middot; **Cited in specs:** -

**Issue (as notified)**

Added clarification to IF-036 to confirm that the Appointment Scenario Code used for Secondary MPANs will mirror that applied to the Primary MPAN (eg COS/CSP/Etc).

What will be applied in the case of Auto Alignment ?

**Proposed solution**

Added clarification to IF-036 to confirm that the (DI-800) Appointment Scenario Code used for Secondary MPANs will mirror that applied to the Primary MPAN (eg COS/CSP/Etc). In cases of Auto-Alignment of MPANs the Appointment Scenatio of (ALG - Auto Alignment of MPAN Service Providers) will be applied.

ALG added as allowable value in DI-800 ( Data Catalogue and Swagger )

<a id="din-564"></a>

### DIN-564: Mandatory Nullable on Swagger

**Raised:** 17/07/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

Is Mandatory Nullable (which is how 'optional' properties are described in the DES138) supposed to be marked as Required & nullable in Swagger? Or should these Mandatory Nullable (optional) properties be marked 'not Required' in Swagger?

In some interfaces Mandatory Nullable properties are marked 'not required' in Swagger while in others they are 'nullable required'. Need to ensure this is applied consistently across all Interfaces.

**Proposed solution**

Need to update Swagger implementation so mandatory nullable is treated consistently across all Interfaces as this is not always consistent. Need to updated E2E001 to provide additional clarity on how this applies to Swagger. Need to ensure DES-138 is aligned.

<a id="din-567"></a>

### DIN-567: Mismatch between Swagger YAML definition in DES-138 and Swagger 1.4 - Swagger Incorrect

**Raised:** 25/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** RealCommonBlocks 1.4

**Issue (as notified)**

Mismatch between Swagger YAML definition in DES-138 and Swagger 1.4. Swagger 1.4 needs to be updated so that it aligns with DES-138. DI-081 to be updated to periodDuration. DI-086 to be updated to supplierEffectiveFromDate. DI-121 to be updated to supplierEffectiveToDate.

**Proposed solution**

Need to update mismatch between Swagger YAML definition in DES-138 and Swagger 1.4. Swagger 1.4 needs to be updated so that it aligns with DES-138. DI-081 to be updated to periodDuration. DI-086 to be updated to supplierEffectiveFromDate. DI-121 to be updated to supplierEffectiveToDate.

<a id="din-571"></a>

### DIN-571: Inconsistency for DI-980 Response Message(s)

**Raised:** 27/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Supporting Docs<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** RealCommonBlocks 1.4

**Issue (as notified)**

For DI-980, the YAML name is responseMessages, however in Swagger, there is inconsistencies:

R0.responseMessages - this is defined as array of DI-980 (responseMessages)<br>
B066.responseMessage - but defined as responseMessages (defined as DI-980 - single)<br>
B092.responseMessage - defined as responseMessage (defined as DI-980 - single)

We need to update DES-138 / Swagger so there is consistenct application of the words responseMessage (for single response) vs responseMessages (where there is an array of responses).

**Proposed solution**

I have updated Swagger 1.4 so that DI-980 definition is applied consistently for single response vs array of responses. For single, it will be responseMessage. For an array of messages, it will be responseMessages. To this effect, B066.responseMessages has been updated to be responseMessage. Also, B066 block has been updated to align with DES-138 to be conditionally mandatory, rather than mandatory.

<a id="din-577"></a>

### DIN-577: DT-983 and DT-000 are missing IF-040 / PUB-040

**Raised:** 27/07/2023 &middot; **Release:** Interim Release 4 &middot; **Change type:** Supporting Docs<br>
**Artefacts:** Swagger 1.4 &middot; **Cited in specs:** DataTypes 1.4

**Issue (as notified)**

DT-983 and DT-000 are missing IF-040 / PUB-040 in Swagger. IF-003, 19, 20 and 50 also need to be added to align with DES\_138.

**Proposed solution**

Need to update Swagger to include IF-040 and PUB-040 in DT-000 and DT-983. I’ve added IF-003 / 019 / 020 / 040 / 050 to DT-000 in Swagger and PUB-003 / 019 / 020 / 040 / 050 to DT-983 in Swagger

<a id="din-587"></a>

### DIN-587: Mis-alignment between R0 mandatory in Swagger vs DES-138

**Raised:** 01/08/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Clarification<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** Interfaces-EventCodes 1.5

**Issue (as notified)**

In DES-138 in the following interfaces, R0 is marked as mandatory, but not mandatory in Swagger - IF-006, IF-008, IF-014, IF-020, IF-026, IF-028, IF-032, IF-039.

**Proposed solution**

In DES-138 in the following interfaces, R0 is marked as mandatory, but not mandatory in Swagger - IF-006, IF-008, IF-014, IF-020, IF-026, IF-028, IF-032, IF-039. Update R0 to be mandatory in these interfaces.

<a id="din-602"></a>

### DIN-602: Add Interface, Event Code enumeration to Swagger for interface blocks

**Raised:** 08/08/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Improved error trapping at interface<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** Interfaces-EventCodes 1.5; Interfaces-EventCodes (inline); SubmitEvents 1.5

**Issue (as notified)**

Interface and Event code validation and alloawable blocks is missing from the DIP. Rather then getting Avanade to code these dependencies the proposal is to intoduce the restrictions into the Swagger

**Proposed solution**

Update the swagger for the majority of interfaces where different event codes require different combinations of optionality for the blocks they reference. An example of this has been done already for IF-001 in the new swagger file Interface-001.

<a id="din-603"></a>

### DIN-603: Clarity on A0 block being removed

**Raised:** 09/08/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** E2E001 E2E Architecture Document Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

Section 4.2.1 of the E2E001 design has a diagram that shows that the A0 common block is removed by the DIP prior to sending out the message to onward particpants. This is inconsistent with the rest of the design. Section 4.2.1 needs to be updated so that this shows A0 not being removed.

**Proposed solution**

Update Section 4.2.1 of E2E001 figure 4 so that this shows A0 not being removed

<a id="din-604"></a>

### DIN-604: Clarity on B066 mandatory on IF-035

**Raised:** 09/08/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

In DES-138, B066 block in IF-035 is shown as mandatory and also defined as mandatory in Swagger. This should be conditionally mandatory as per B019, so this needs to be updated to conditionally mandatory in DES-138 and also in Swagger 1.5.

**Proposed solution**

Update B066 block in IF-035 to mandatory where event code DCC-MDR Outcome Swagger 1.5, no change in DES138

<a id="din-625"></a>

### DIN-625: B092 should also be an array to allow MPRS to populate multiple rejections

**Raised:** 18/08/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue Swagger 1.5 &middot; **Related:** DI-210 &middot; **Cited in specs:** Interfaces-EventCodes 1.5

**Issue (as notified)**

B092 should also be array to allow MPRS to populate multiple rejections

**Proposed solution**

Consider breaking out DI-980 into an array in B092 block of IF-035. Block B099 added containing DI-979 and DI-980

<a id="din-635"></a>

### DIN-635: Status Code needs tidying in StandardResponseBodyType

**Raised:** 04/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

4In the “StandardResponseBodyType” definition, there is a required property called "statusCode" that is not listed among the properties. Could you please address this inconsistency?

**Proposed solution**

Simple update

<a id="din-637"></a>

### DIN-637: Data Catalogue items incorrectly use maximum and minimum

**Raised:** 04/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Dat Interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.5; DataTypes 1.5

**Issue (as notified)**

String need to be range bounded by maxLength & minLength

**Proposed solution**

Update swagger so that maxLength and minLength are used instead of maximum and minimum

<a id="din-639"></a>

### DIN-639: DI-138-Customer-Direct-Contract-Data-Service-DIP-ID & DI-140-Customer-Direct-Contract-Metering-Service-DIP-ID to be nullable

**Raised:** 04/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.5

**Issue (as notified)**

Update both to be nullable

**Proposed solution**

Update swagger so that DI-138-Customer-Direct-Contract-Data-Service-DIP-ID & DI-140-Customer-Direct-Contract-Metering-Service-DIP-ID are DT-006N, i.e. nullable

<a id="din-640"></a>

### DIN-640: Custom Block: B022, Field: Metering Point Postcode. Interface Catalogue specifies CMO as ‘M’ for IF-018, all other interfaces specify CMO as ‘O’.

**Raised:** 05/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** RealCommonBlocks 1.5

**Issue (as notified)**

Update DES138 so that all versions are the same and marked as optional

Custom Block: B022, Field: Metering Point Postcode. Interface Catalogue specifies CMO as ‘M’ for IF-018, all other interfaces specify CMO as ‘O’.

**Proposed solution**

Update DES138 so that all versions of B022 are the same and fields marked as optional

<a id="din-641"></a>

### DIN-641: Custom Block: B022, Field: Metering Point Postcode. Interface Catalogue specifies no min length, but min length of 6 specified in Swagger.

**Raised:** 05/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** swagger &middot; **Cited in specs:** DataTypes 1.5; RealCommonBlocks 1.5

**Issue (as notified)**

Update swagger to align

**Proposed solution**

Update swagger to align minlength removed from DT007(N)

<a id="din-643"></a>

### DIN-643: B029 Fields marked as mandatory

**Raised:** 05/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

B029 Condtitonal mandatory marked as required. Block will be conditional

**Proposed solution**

Update DES138 & swagger

<a id="din-644"></a>

### DIN-644: DI-122 Profile Class has a minLength of 2 in Swagger.

**Raised:** 05/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.5

**Issue (as notified)**

add minLength clause

**Proposed solution**

Update swagger DI-122 Profile Class to minLength =2 in swagger

<a id="din-646"></a>

### DIN-646: DT-002N-MPAN requires a minLength of 13

**Raised:** 05/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataTypes 1.5

**Issue (as notified)**

add minLength clause

**Proposed solution**

Update DT-002N-MPAN to min length & max length 13 in swagger

<a id="din-647"></a>

### DIN-647: Replace reportId with interfaceId in the ECS reports

**Raised:** 06/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Reporting correction<br>
**Artefacts:** MHHSP - ERI011B - ECS Reports - External Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.5

**Issue (as notified)**

Replace reportId with interfaceId in the ECS reports to make S0 block consistent across all reports/interfaces

**Proposed solution**

Update swagger & MHHSP - ERI011B - ECS Reports - External v5.4

<a id="din-648"></a>

### DIN-648: DI-496 data item

**Raised:** 06/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Reporting correction<br>
**Artefacts:** MHHSP - ERI011B - ECS Reports - External MHHSP - ERI011A - ECS Reports - Internal Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

This data item was given a max value of 48, however the max value should be 50 to allow for the clock change day in October which has 50 settlement periods.

**Proposed solution**

All settlements reports will be in clock time and can have 46, 48 or 50 Settlement Periods. DI-496 is INT(3) to allow for a change to 15 minute Settlement Periods which would require a value of 100 for the Autumn Clock Change in the future. Maximum value in Swagger and ECS Reports to be updated to 50 for half hourly settlement periods.

<a id="din-650"></a>

### DIN-650: Introduction of Compressed Payloads into DIP Messages

**Raised:** 06/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP - ERI011A - ECS Reports - Internal &middot; **Cited in specs:** ECS-Reports 1.5; Interfaces-EventCodes 1.5; SubmitEvents 1.5

**Issue (as notified)**

Detailed analysis of the some of the ECS reports, specifically REP003, has found that some of the reports can potentially grow to a very large size ~ 12MB. Within MHHS message design there is a notional upper limit for the size of messages which is 1MB, and hence these messages will exceed this constraint.

**Proposed solution**

The proposal is that the Sender (ECS) compresses the report and base64 encodes the data into the CustomBlock. The recipient will know that a specific message flow is compressed, and hence will need to decompress the payload.

The proposal is to use gzip for the compression.

This new pattern for compressed payloads will be initially introduced for the following reports:

REP-002 LDSO report for DUoS – aggregated data

REP-002A Embedded Network report for DUoS – aggregated data

REP-003 BM Unit Allocated Demand Volumes to Market Participants

REP-004 Supplier Deemed Take Report

REP-006 Aggregated Uncorrected volumes by CCC to Market Participants

REP-007 VAS Exception Report to Suppliers and BSCCo

REP-008 MDS Exception Report to LDSOs

REP-009 EMRS Report for Suppliers

A covering statement has been included within the Introduction tab of ECS reports which highlights the changes made to Swagger.

<a id="din-652"></a>

### DIN-652: DI-091-Number-Of-Displayed-Register-Digits update in DES138 to reflect the range 0-9

**Raised:** 07/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 - Interface Doc &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

DI-091-Number-Of-Displayed-Register-Digits update in DES138 to reflect the range 0-9

**Proposed solution**

Update DI-091 in the data catalogue to have the correct min (0)/ max(9) values

<a id="din-653"></a>

### DIN-653: MO block removed from IF-047

**Raised:** 07/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.5

**Issue (as notified)**

MO block removed from IF-047

**Proposed solution**

M0 block removed from IF-047

<a id="din-654"></a>

### DIN-654: DI-130 RMP and DI-131 MP status maxlength

**Raised:** 07/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** DataCatalogue 1.5

**Issue (as notified)**

Reduce maxlength to align with eumerated type (50-&gt;1)

**Proposed solution**

Max length updated to 1 in Swagger for DI-130 RMP and DI-131 MP status

<a id="din-655"></a>

### DIN-655: Add a set no additional properties to false

**Raised:** 08/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** ECS-Reports 1.5; Interfaces-EventCodes 1.5; RealCommonBlocks 1.5

**Issue (as notified)**

Adding a set no additional properties condition to the swagger objects improves the validation

**Proposed solution**

Add "additionalProperties: false" to all schema objects in swagger so that no additional properties / fields can be attached to an object that are not specficied in the schema.

<a id="din-656"></a>

### DIN-656: All S1 properties to be mandatory

**Raised:** 11/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** RealCommonBlocks 1.5

**Issue (as notified)**

Ensure all S1 properties are mandatory as per DES-138 in Swagger 1.5

**Proposed solution**

Ensure all S1 properties are mandatory nullable as per DES-138 in Swagger 1.5

<a id="din-659"></a>

### DIN-659: Update REP007

**Raised:** 12/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** ECS-Reports 1.5

**Issue (as notified)**

Update REP007 to include blocks R007

**Proposed solution:** as the issue description above.

<a id="din-662"></a>

### DIN-662: Update Sort Code and Account Number validation

**Raised:** 14/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-ERI011B- ECS Reports &middot; **Cited in specs:** DataTypes 1.5

**Issue (as notified)**

DT-035-Sortcode and DT-035-Bank Acount Number have incorrect min / max Lengths. Sort Code should be min 6, max 8 with a regex applied for validation. Account number should be min 8 and max 10, with a regex for extra validation

**Proposed solution**

DT-035-Sortcode and DT-035-Bank Acount Number have incorrect min / max Lengths. Sort Code should be min 6, max 8 with a regex applied for validation. Account number should be min 8 and max 10, with a regex for extra validation. This needs to be updated in ER011B and Swagger 1.5

<a id="din-663"></a>

### DIN-663: There are missing regular expressions that would improve the swagger schema validation

**Raised:** 14/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** DataTypes 1.5

**Issue (as notified)**

There are various data types that would benefit from regex added to improve validation. In addition, there could be new data types created / regex added to improve consistency and validation.

**Proposed solution**

There are various data types that would benefit from regex added to improve validation. In addition, there could be new data types created / regex added to improve consistency and validation. This needs to be updated in Swagger 1.5. The proposed regexes are for the following data types/items:<br>
DT-002 MPAN -<br>
DT-026 Group Correction Factor<br>
DT-027 MPID

<a id="din-666"></a>

### DIN-666: Data Type / Data Type Reference inconsistencies in DES-138.

**Raised:** 15/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** DataCatalogue 1.5

**Issue (as notified)**

Fix any IR5 Data Type / Data Type Reference inconsistencies between DES-138 & Swagger (between Data Catalogue Tab and IF / Common tabs)

**Proposed solution**

Fix any IR5 Data Type / Data Type Reference inconsistencies between DES-138 & Swagger (between Data Catalogue Tab and IF / Common tabs).

Data Type Inconsistencies - DES-138 updates<br>
DI-000 is defined as a String 8, but in IF-040 and IF-045 this is defined as a String 6, so DES-138 has been updated to align.<br>
DI-019 is defined as a string 50 in IF-032, but in IF-034 and 36, is defined as String 10. In IF-035 this is blank. Updated IF-034, 35 and 36 so that DI-019 is a String 50. Swagger updated to align.<br>
DI-020 is defined as a string 50 in IF-032, but in IF-034 and 36, is defined as String 10. In IF-035 this is blank. Updated IF-034, 35 and 36 so that DI-020 is a String 50. Swagger updated to align.<br>
IF-023, B029, DI-026, DES-138 updated so Data Type is DT-003 to align with Swagger.<br>
IF-023, B035, DI-038, DES-138 updated so Data Type is DT-002 to align with Swagger.<br>
IF-023, B053, DI-041, DES-138 updated so Data Type is DT-016N to align with Swagger.<br>
IF-023, B053, DI-042, DES-138 updated so Data Type is DT-016N to align with Swagger.<br>
IF-023, B053, DI-044, DES-138 updated so Data Type is DT-016N to align with Swagger.<br>
IF-023, B053, DI-045, DES-138 updated so Data Type is DT-016N to align with Swagger.<br>
IF-033, B037, DI-075, DES-138 updated so Data Type is DT-002N to align with Swagger.<br>
IF-033, B037, DI-079, DES-138 updated so Data Type is DT-002N to align with Swagger.<br>
IF-050, B080, DI-111, DES-138 updated so Data Type is DT-003N to align with Swagger.<br>
IF-051, B080, DI-111, DES-138 updated so Data Type is DT-003N to align with Swagger.<br>
IF-050, B080, DI-112, DES-138 updated so Data Type is DT-003N to align with Swagger.<br>
IF-051, B080, DI-112, DES-138 updated so Data Type is DT-003N to align with Swagger.<br>
IF-014, B047, DI-147, DES-138 updated so Data Type is DT-016 to align with Swagger.<br>
IF-013, B049, DI-159, DES-138 updated so Data Type is DT-003 to align with Swagger.<br>
IF-003, B094, DI-159, DES-500 updated so Data Type is DT-003 to align with Swagger.<br>
IF-003, B008, DI-159, DES-813 updated so Data Type is DT-006 to align with Swagger.<br>
IF-003, B009, DI-159, DES-816 updated so Data Type is DT-006 to align with Swagger.<br>
DIP Common, D0, DI-986 removed Data Type from DES-138 and Swagger.

Data Type Inconsistencies – Swagger updates<br>
IF-036, B068, DI-018 Swagger updated so Data Type is DT003N to align with DES-138.<br>
IF-051, B082, DI-023 Swagger updated so Data Type is DT003N to align with DES-138.<br>
IF-038, B021, DI-138, Swagger updated so Data Type is DT-006 to align with DES-138.<br>
IF-039, B021, DI-138, Swagger updated so Data Type is DT-006 to align with DES-138.<br>
IF-001, B006, DI-139, Swagger updated so Data Type is DT-006 to align with DES-138.<br>
IF-038, B020, DI-140, Swagger updated so Data Type is DT-006 to align with DES-138.<br>
IF-039, B020, DI-140, Swagger updated so Data Type is DT-006 to align with DES-138.<br>
IF-024, B058, DI-152, Swagger updated so Data Type is DT-016 to align with DES-138.

<a id="din-667"></a>

### DIN-667: Mandatory / Optional blocks inconsistencies between DES-138 & Swagger

**Raised:** 16/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** RealCommonBlocks 1.5

**Issue (as notified)**

Fix any IR5 Mandatory / Optional blocks inconsistencies between DES-138 & Swagger

**Proposed solution**

Fix any IR5 Mandatory / Optional blocks inconsistencies between DES-138 & Swagger.

Mandatory / Optional / Nullable Inconsistencies<br>
DIP Common, S1, DI-985 is Optional in Swagger and has been updated to be Mandatory to align with DES-138.<br>
DIP Common, S1, DI-996 is Optional in Swagger and has been updated to be Mandatory to align with DES-138.<br>
IF-013, B049, DI-161 is Optional in Swagger and has been updated to be Mandatory to align with DES-138.

<a id="din-668"></a>

### DIN-668: Nullable / Optional Data Type / property inconsistencies between DES-138 & Swagger

**Raised:** 17/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

Fix any IR5 Nullable / Optional Data Type / property inconsistencies between DES-138 & Swagger

**Proposed solution**

Fix any IR5 Nullable / Optional Data Type / property inconsistencies between DES-138 & Swagger.

Nullable / No nulls Inconsistencies<br>
DI-988 is nullable in DES-138 but no nulls in Swagger, so Swagger to be updated so it is nullable to align with DES-138.<br>
DI-123 is nullable in DES-138 but no nulls in Swagger, so Swagger to be updated so it is nullable to align with DES-138.<br>
DI-150 is nullable in Swagger, to be updated in Swagger so this is Mandatory no nulls to align with DES-138.

DI-018, update DES-138 so value is Mandatory nullable to align with Swagger.<br>
DI-138, update DES-138 so value is Mandatory nullable to align with Swagger.<br>
DI-023, DI-026 update DES-138 so value is Mandatory nullable to align with Swagger.

<a id="din-669"></a>

### DIN-669: Min / Max Values inconsistencies between DES-138 & Swagger

**Raised:** 18/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 MHHSP-DES138-Interface Catalogue &middot; **Cited in specs:** -

**Issue (as notified)**

Fix any IR5 Min / Max Values inconsistencies between DES-138 & Swagger

**Proposed solution**

Fix any IR5 Min / Max Values inconsistencies between DES-138 & Swagger.

Min / Max Inconsistencies<br>
DI-019 update Swagger max length to be 50 to align with DES-138<br>
DI-218 update Swagger to align with DES-138 min / max values.<br>
DI-300 update Swagger to align with DES-138 min / max values.

DI-081 update DES-138 to have a max of 30 to align with Swagger.<br>
DI-091 update DES-138 to have a max of 9 to align with Swagger.<br>
DI-152 update DES-138 to have a max length of 13 to align with Swagger.<br>
DI-161 update DES-138 to align with Swagger value of 9999999.<br>
DI-167 update DES-138 to align with Swagger min / max values.<br>
DI-168 update DES-138 to align with Swagger min / max values.<br>
DI-190 update DES-138 to align with Swagger max value of 50.<br>
DI-194 update DES-138 to align with Swagger max value of 50.<br>
DI-990 update DES-138 to align with Swagger max value of 65.<br>
DI-992 update DES-138 to align with Swagger max value of 10.<br>
DI-081 update DES-138 to have a min of 30 to align with Swagger.

<a id="din-670"></a>

### DIN-670: Unclear whether webhook URL's accept ports

**Raised:** 15/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 E2E001 &middot; **Cited in specs:** -

**Issue (as notified)**

Need to make it clearer in E2E design and Swagger whether port numbers are allowed in webhook / URLs and any formatting / options for environments

**Proposed solution**

Need to make it clearer in E2E design and Swagger whether port numbers are allowed in webhook / URLs and any formatting / options for environments<br>
E2E001 Section 4.5 updated

<a id="din-672"></a>

### DIN-672: B033 has 9 required fields, but only available. Naming is also inconsistent for some of the required fields that do not exist.

**Raised:** 19/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

B033 has 9 required fields, but only 8 are available. Naming is also inconsistent for some of the required fields that do not exist. Swagger needs to be updated to align with available fields and DES-138 mandatory values.

**Proposed solution**

Fix any values in Swagger than do not align with required fields and ensure number of required fields aligns with number of fields available.<br>
-metering point postcode removed from required fields in B033

<a id="din-673"></a>

### DIN-673: Floating Point number regexes

**Raised:** 21/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.5 &middot; **Cited in specs:** DataTypes 1.5

**Issue (as notified)**

DIN 267 inadvertently updated regexes to a pattern which does not align to the agreed format as of Technical Design Working Group Work-Off Issue D-0408th November 2022. The regexes need to align to what was agreed.

**Proposed solution**

Update regex patterns for the following data types: DT-016, DT-022, DT-023, DT-024, DT-025, DT-030, DT-031, DT-032, DT-033

<a id="din-677"></a>

### DIN-677: Additional information added to IF-020 for Linked MPANs

**Raised:** 26/09/2023 &middot; **Release:** Interim Release 5 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-DES138-Interface Catalogue Swagger 1.5 &middot; **Cited in specs:** -

**Issue (as notified)**

On linking MPAN's, information is missing in IF-020 ( as provided in IF-002 ) to allow participants to interpret the flow. This needs adding to IF-020. Swagger updated accordingly

**Proposed solution**

Agreed with SCS, for Import / Export Events ONLY, to add in the blocks that are present in the IF-002 namely B035 Linked MPANs / B-036 Linked Meter Info / B-075 MAP Info to IF-020.

<a id="din-680"></a>

### DIN-680: Update to DI-322/DI-323 MHHS data type

**Raised:** 27/09/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Reporting correction<br>
**Artefacts:** MHHSP - ERI011B - ECS Reports - External MHHSP - ERI011A - ECS Reports - Internal Swagger &middot; **Cited in specs:** DataCatalogue 1.6; DataTypes 1.6; DataTypes (inline)

**Issue (as notified)**

The MHHS Data types for DI-322 and DI-323 requires an update to align with the SVA data catalogue as these 2 data items are reported to 9 decimal places. Swagger will also need to be updated to align with the ECS reports

**Proposed solution**

Updated MHHS data types and definitions for DI-322 and DI-323 within the ECS Data catalogue and where it appears in the reports. The Min and Max values have also been updated due to the change in data type. This change has been made in Swagger.

Data types have been updated to a String 20(±9.9).

<a id="din-684"></a>

### DIN-684: Addition of REP-003A

**Raised:** 03/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Reporting correction<br>
**Artefacts:** MHHSP - ERI011B - ECS Reports - External Swagger &middot; **Cited in specs:** DataTypes 1.6; DataTypes (inline); ECS-CommonBlocks (inline); ECS-Reports 1.6; Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline); RealCommonBlocks 1.6; SubmitEvents 1.6

**Issue (as notified)**

As part of the Tranche 1 Transition Design and following approval from DAG a new report has been included within ECS Reports, MHHS-REP-003A.<br>
The intention is to retain the existing data flows in transition for the non-migrated MPANs and send the new DIP Flows or DTN flows for the migrated MPAN. This is due to the change in the CCCids which have different characteristics in the new world. The ELEX-REP-003A has been developed such that the CCC totals across migrated and non-migrated MPANS can be presented.

Suppliers with MPANs in both Legacy and MHHS can expect:<br>
D0296 – just legacy data – as now, pipe delimited dataflow received via the DTN<br>
REP-D0296 – just MHHS data – still a pipe delimited dataflow received via the DTN – will have a new Dxxxx identifier<br>
REP-003 – just MHHS data – a JSON message received via the DIP<br>
REP-003a – both legacy and MHHS data – a JSON message received via the DIP

**Proposed solution**

Inclusion of MHHS-REP-003A to the ECS reports. Swagger has been updated to align with ECS reports catalogue with new reports interface REP-003a and associated common block, custom block and data catalogue items as per reports catalogue.

<a id="din-689"></a>

### DIN-689: Minor updates to DES138/Swagger for Sims& Ems audit

**Raised:** 05/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Cited in specs:** DataCatalogue (inline); RealCommonBlocks (inline)

**Issue (as notified)**

Minor differences between DES138 & swagger from sims & ems audit

**Proposed solution**

Incorporate differences between DES138 & swagger from sims & ems audit

<a id="din-694"></a>

### DIN-694: Update IF-007-EnergisationStatusChange event code

**Raised:** 06/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Update event code [EnergisationStatusFailure] to [EnergisationStatusChange] for IF-007-EnergisationStatusChange

**Proposed solution:** as the issue description above.

<a id="din-696"></a>

### DIN-696: IF-018 mandatory blocks for Energy Direction & NUM Indicatory

**Raised:** 06/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Add B023 is required for IF-018-EnergyDirection and IF-018-MUMIndicator

**Proposed solution**

Add B023 in IF-018-EnergyDirection and IF-018-MUMIndicator

<a id="din-697"></a>

### DIN-697: Add required fields to IF-023

**Raised:** 06/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.5.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Add required field to custom block in IF-023

**Proposed solution:** as the issue description above.

<a id="din-698"></a>

### DIN-698: Add required field to IF-040

**Raised:** 06/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes (inline)

**Issue (as notified)**

Add B059 to required field in IF-040

**Proposed solution:** as the issue description above.

<a id="din-699"></a>

### DIN-699: IF-036 DSAppActive optional B068 block

**Raised:** 06/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes (inline)

**Issue (as notified)**

Remove B068 from required fields for IF-036 DSAppActive

**Proposed solution:** as the issue description above.

<a id="din-700"></a>

### DIN-700: Recipient ID specified twice in replay/requeue API

**Raised:** 09/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** SubmitEvents 1.5.1

**Issue (as notified)**

Remove recipient id from request body of API call as already specified on path

**Proposed solution**

Remove recipient id from request body (in the MessageRequest object) of API call as already specified on path. This applies to replay and requeue API endpoints.

<a id="din-708"></a>

### DIN-708: IF-004 B093 block is mandatory

**Raised:** 09/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Audit of swagger IF-004 B093 block is mandatory

**Proposed solution**

Update IF-004 B093 block to mandatory

<a id="din-709"></a>

### DIN-709: IF-021 and IF-014 custom block differences

**Raised:** 09/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138, Swagger 1.6 &middot; **Cited in specs:** Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-021/14 have different structure, ideally they should be the same - the B045 block does not need to be an array

**Proposed solution**

Aligned IF-014 to IF-021 so that multiple B045 blocks are not allowed

<a id="din-710"></a>

### DIN-710: IF-016 requires update to include IF-013 variant

**Raised:** 09/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138, Swagger 1.6 &middot; **Cited in specs:** Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline); SubmitEvents 1.6

**Issue (as notified)**

IF-016 definition needs to include replayed IF-013 data.

**Proposed solution**

At present in DES-138 only the IF-021/14 variants are described in the IF-016 data, this needs to be extended to include the IF-013 variant. This change has been to be reflected in the Swagger. Added validation rules and response codes to IF-015 to be included in IF-016.

<a id="din-713"></a>

### DIN-713: Rel 1.2.1 S1 updates in swagger

**Raised:** 10/10/2023 &middot; **Release:** Interim Release 2.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES-138 Interface Catalogue Swagger 1.2.1 &middot; **Cited in specs:** -

**Issue (as notified)**

SenderRoleId & SenderTimestamp updated in required section in S1 object to fix problem introduced in v1.2

**Proposed solution**

Update sentTimestamp to senderTimestamp, senderRole to senderRoleID in S1 block

<a id="din-714"></a>

### DIN-714: Rel 1.2.1. B033 updates in swagger

**Raised:** 10/10/2023 &middot; **Release:** Interim Release 2.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES-138 Interface Catalogue Swagger 1.2.1 &middot; **Cited in specs:** -

**Issue (as notified)**

Remove meteringPointPostcode from required section of B033 object

**Proposed solution**

Update B033 remove meteringPointPostCode from B033

<a id="din-715"></a>

### DIN-715: Rel 1.2.1. D091 update

**Raised:** 10/10/2023 &middot; **Release:** Interim Release 2.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES-138 Interface Catalogue Swagger 1.2.1 &middot; **Cited in specs:** -

**Issue (as notified)**

DI-091 update maximum: 1-&gt;9, minimum 1-&gt;0

**Proposed solution**

Update DI-091-Number-Of-Displayed-Digits to maximum 9 and minimum 0 in the Swagger. Including updates to 01-Data Catalogue, IF-002, IF-005, IF-006, IF-033 in the Interface Catalogue to align with Swagger.

<a id="din-719"></a>

### DIN-719: Update to DI-103 Configurable Register Id to min length of 1, max length of 2

**Raised:** 11/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138, Swagger &middot; **Cited in specs:** DataCatalogue 1.5.1; DataCatalogue (inline)

**Issue (as notified)**

Allow Configurable Register ID's (DI-103) to be provided with min length of 1 and max length of 2 in both swagger and DES138 so that, for example, either 1 or 01 are accepted.

**Proposed solution**

Updated Data Catalogue for DI-103 (Configurable Register ID) to Min length of 1 (from 2) and updated Swagger accordingly. Added REGEX to Swagger. Regex takes the form ^\\d{1,2}$

<a id="din-720"></a>

### DIN-720: Update to DI-122 Profile Class to min length of 1, max length of 2

**Raised:** 11/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138, Swagger &middot; **Cited in specs:** DataCatalogue 1.5.1; DataCatalogue (inline)

**Issue (as notified)**

Allow Profile Class (DI-122) to be provided with min length of 1 and max length of 2 in both swagger and DES138 so that, for example, either 1 or 01 are accepted.

**Proposed solution**

Updated Data Catalogue for DI-122 (Profile Class) to Min length of 1 (from 2) and updated Swagger accordingly. Added REGEX to Swagger. Regex takes the form ^\\d{1,2}$

<a id="din-722"></a>

### DIN-722: Remove Recipient Roles from A0.always object.

**Raised:** 12/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** RealCommonBlocks 1.5.1; RealCommonBlocks (inline)

**Issue (as notified)**

Remove Recipient Roles from A0.always object as roles are always resolved to DIP Ids

**Proposed solution**

Update Swagger to remove Recipient Roles from A0.always

<a id="din-723"></a>

### DIN-723: OffPeakDeclarationProportion spelt on B097 spelt incorrect

**Raised:** 12/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

OffPeakDeclarationProportion spelt 'OffPeakDeclatationProportion' on B097.

**Proposed solution**

Updated spelling in Swagger so that 'OffPeakDeclarationProportion spelt 'OffPeakDeclatationProportion' on B097.

<a id="din-724"></a>

### DIN-724: DT-000 Interface ID to include REP-002A & IF-004

**Raised:** 12/10/2023 &middot; **Release:** Interim Release 5.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataTypes 1.5.1

**Issue (as notified)**

DT-000 Interface ID to include REP-002B & IF-004 as they are missing

**Proposed solution**

Add REP-002B & IF-004 to the enumerated list for DT-000

<a id="din-729"></a>

### DIN-729: DI-838 to include null on the enum values

**Raised:** 17/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.6 &middot; **Cited in specs:** DataCatalogue 1.6; DataCatalogue (inline)

**Issue (as notified)**

DI-838 in Swagger is mandatory nullable and this is an enumerated list so needs to include null in the enumeration to ensure this aligns to DES\_138.

**Proposed solution**

Updated Swagger DI-838 to ensure that null is a value in the enumerated list given this is a mandatory nullable field so that this now aligns to DES-138.

<a id="din-731"></a>

### DIN-731: Swagger does not resolve ECS reports

**Raised:** 18/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger 1.6, ER1011B ECS Reports External &middot; **Cited in specs:** Interfaces-EventCodes 1.6; Interfaces-EventCodes (inline)

**Issue (as notified)**

Since the ECS reports are now compressed in DIP messages the ECS report strcutre is not resolved in the swagger.

**Proposed solution**

Added a field to each ECS payload that defines the structure of the corresponding report. This will be an optional item, hence not populated, however it will present the resolved structure of the report.

<a id="din-745"></a>

### DIN-745: DI-120 Additional Information should be mandatory nullable

**Raised:** 27/10/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

DI-120 was made non nullable in IR5.1 in Swagger. This needs to be corrected so that DI-120 is used in multiple places and needs to be mandatory nullable.

**Proposed solution**

Make DI-120 Additional Information Mandatory nullable in Swagger to align with DES-138.

<a id="din-748"></a>

### DIN-748: Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength

**Raised:** 27/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.6 &middot; **Cited in specs:** DataCatalogue 1.6; DataCatalogue (inline)

**Issue (as notified)**

Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength should not have a maxLength validation attribute as it is an integer type. This means the schema itself does not validate against the rules for these types of schemas.

**Proposed solution**

DI-487-Total-Number-Energised-MPANs maxLength attribute should be length as it is an integer type.

<a id="din-749"></a>

### DIN-749: SchemaBug - DipMessage.payload is not a required property

**Raised:** 27/10/2023 &middot; **Release:** Interim Release 6 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.6 &middot; **Cited in specs:** SubmitEvents 1.6; SubmitEvents (inline)

**Issue (as notified)**

SchemaBug - DipMessage.payload is not a required property, therefore different property names will pass validation without being checked - this means if you spell it "Payload" with a capital P instead it will effectively skip validation resulting in a false positive.

**Proposed solution**

‘payload’ needs to be a required attribute for the DIPMessage object.

<a id="din-766"></a>

### DIN-766: Clarity required on values expected for /dip-channel/{id} for submitEvents on Swagger

**Raised:** 07/11/2023 &middot; **Release:** Interim Release 2.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger 1.2.2 &middot; **Related:** DIN-464 &middot; **Cited in specs:** -

**Issue (as notified)**

The {id} in /dip-channel/{id} for submitEvents on Swagger should accept values that are the same as the enumeration in DI-000 to ensure consistency. At the moment, this is not clear in Swagger, so this needs to be updated to make this clearer.

**Proposed solution**

Updates made to Swagger 1.2.2, so the correct enumerations / values are available to align with values in DI-000 to ensure consistency and avoid any ambiguity between interfaces and reports.

Updated to remove PublicationConfig and RestConfig in favour of a single config WebhookConfig.

<a id="din-767"></a>

### DIN-767: Swagger incorrect for IF-043

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN-772 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

For IF-043 the validation is failing due to the Custom Block. The required property name is ‘CustomBlock’ but the actual name is ‘IF-043-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

**Proposed solution**

Update IF-043 so that it uses the required property name is ‘CustomBlock’ but the actual name is ‘IF-043-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

<a id="din-768"></a>

### DIN-768: Event Code inconsistency between Swagger and ECS Reports for REP-901

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ECS Report Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

On REP-901 report, the event code in the reports catalogue is defined [DUoS\_EmbeddedLDSO\_Agg\_Inv\_Data] and [DUoS\_Supplier\_Agg\_Inv\_Data] whereas on the Swagger Document it’s DUoSSupplierInvData. Need to fix this inconsistency innSwagger.

**Proposed solution**

Update the ECS reports catalogue to align with Event Code naming standard (used in other Interfaces) and to align with Swagger. On REP-901 report, the event code in the reports catalogue is defined [DUoS\_EmbeddedLDSO\_Agg\_Inv\_Data] and [DUoS\_Supplier\_Agg\_Inv\_Data] whereas on the Swagger Document it’s DUoSSupplierInvData. Swagger has also been updated to align.

<a id="din-769"></a>

### DIN-769: Updates to MHHSP-ERI011B (IR5) not reflected in the swagger

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-ERI011B, Swagger &middot; **Cited in specs:** DataCatalogue 1.7

**Issue (as notified)**

There appears to be several updates to the reporting spreadsheet that did not have a corresponding update in the swagger. The R901-05 block in Swagger is missing an attribute; DI-613.<br>
The spreadsheet has incorrect SVA data types for these two new items

**Proposed solution**

Update R901-05 block in Swagger; DI-613.

Update MHHSP-ERI011B; the incorrect SVA data types for these two new items.

<a id="din-770"></a>

### DIN-770: Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger &middot; **Related:** DIN-773 &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025. This needs to be updated in the list of enumerated value to be IF-026.

**Proposed solution**

Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025. This needs to be updated in the list of enumerated value to be IF-026 in Swagger.

<a id="din-771"></a>

### DIN-771: R900-03. listOfMPANSOnsite should be listOfMPANSOnSite

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger &middot; **Cited in specs:** ECS-CommonBlocks (inline)

**Issue (as notified)**

Typo in swagger - R900-03. listOfMPANSOnsite should be listOfMPANSOnSite

**Proposed solution**

Update R900-03. listOfMPANSOnsite to listOfMPANSOnSite

<a id="din-772"></a>

### DIN-772: Swagger incorrect for IF-043

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger &middot; **Related:** DIN-767 &middot; **Cited in specs:** -

**Issue (as notified)**

For IF-043 the validation is failing due to the Custom Block. The required property name is ‘CustomBlock’ but the actual name is ‘IF-043-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

**Proposed solution**

Update IF-043 so that it uses the required property name is ‘CustomBlock’ but the actual name is ‘IF-043-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

<a id="din-773"></a>

### DIN-773: Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025

**Raised:** 13/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger &middot; **Related:** DIN-770 &middot; **Cited in specs:** -

**Issue (as notified)**

Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025. This needs to be updated in the list of enumerated value to be IF-026.

**Proposed solution**

Swagger for IF-026 for variant IF-026-SSCandProfileClass contains incorrect enumeration for IF-025. This needs to be updated in the list of enumerated value to be IF-026 in Swagger.

<a id="din-777"></a>

### DIN-777: IF-001-ChangeOfSupplier required fields on CommonBlocks are incorrect

**Raised:** 16/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Design Ambiguous<br>
**Artefacts:** Swagger &middot; **Related:** DIN-785 &middot; **Cited in specs:** -

**Issue (as notified)**

The required fileds on the common block are set to commonblock and customblock, they need to be set to S1 etc.

**Proposed solution**

The required fileds on the common block are set to commonblock and customblock, they need to be set to S1 etc. This has been updated in Swagger so the common block in IF-001 now contains the correct required blocks. Only an issue with 5.+ not 2.+

<a id="din-778"></a>

### DIN-778: Fix enumeration on the PUB domain for the following PUBs; PUB-004, PUB-019, PUB-020, PUB-040 and PUB-050 in DT-983. Same IF's added for DT-000.

**Raised:** 17/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

There are a number of values missing from the enumeration in the DT-983 for the Interfaces defined. These are PUB-004, PUB-019, PUB-020, PUB-040 and PUB-050. There are a number of values missing from the enumeration in the DT-000 for the Interfaces defined. These are IF-004, IF-019, IF-020, IF-040 and IF-050.

**Proposed solution**

PUB-004, PUB-019, PUB-020, PUB-040 and PUB-050 are missing from DT-983 that defines the enumeration of available values, so these have been added. IF-004, IF-019, IF-020, IF-040 and IF-050 are missing from DT-000 that defines the enumeration of available values, so these have been added.

<a id="din-781"></a>

### DIN-781: Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength

**Raised:** 21/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-748, DIN-783 &middot; **Cited in specs:** -

**Issue (as notified)**

Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength should not have a maxLength validation attribute as it is an integer type. This means the schema itself does not validate against the rules for these types of schemas.

**Proposed solution**

DI-487-Total-Number-Energised-MPANs maxLength attribute should be length as it is an integer type.

<a id="din-782"></a>

### DIN-782: SchemaBug - DipMessage.payload is not a required property

**Raised:** 21/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-749, DIN-784 &middot; **Cited in specs:** -

**Issue (as notified)**

SchemaBug - DipMessage.payload is not a required property, therefore different property names will pass validation without being checked - this means if you spell it "Payload" with a capital P instead it will effectively skip validation resulting in a false positive.

**Proposed solution**

‘payload’ needs to be a required attribute for the DIPMessage object.

<a id="din-783"></a>

### DIN-783: Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength

**Raised:** 21/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-748, DIN-781 &middot; **Cited in specs:** -

**Issue (as notified)**

Schema Bug - DI-487-Total-Number-Energised-MPANs.maxLength should not have a maxLength validation attribute as it is an integer type. This means the schema itself does not validate against the rules for these types of schemas.

**Proposed solution**

DI-487-Total-Number-Energised-MPANs maxLength attribute should be length as it is an integer type.

<a id="din-784"></a>

### DIN-784: SchemaBug - DipMessage.payload is not a required property

**Raised:** 21/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-749, DIN-782 &middot; **Cited in specs:** -

**Issue (as notified)**

SchemaBug - DipMessage.payload is not a required property, therefore different property names will pass validation without being checked - this means if you spell it "Payload" with a capital P instead it will effectively skip validation resulting in a false positive.

**Proposed solution**

Swagger updated so that ‘payload’ has been added as a required attribute for the DIPMessage object.

<a id="din-785"></a>

### DIN-785: IF-001-ChangeOfSupplier required fields on CommonBlocks are incorrect

**Raised:** 21/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-777 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

The required fields on the common block are set to commonblock and customblock, they need to be set to S1 etc.

**Proposed solution**

Update IF-001-ChangeOfSupplier required fields on CommonBlocks that are incorrect

<a id="din-788"></a>

### DIN-788: Reconnection of MPAN (provided that CSS DeRegistration has not completed)

**Raised:** 22/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Process Model correction<br>
**Artefacts:** BP007, BR003, BR004, DES-138, Swagger &middot; **Cited in specs:** DataCatalogue (inline); Interfaces-EventCodes (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline)

**Issue (as notified)**

New BP009B - would need IF-009 Event Code. "Reconnected" to SUPC only and Re-issue of IF-50 to EES for MPRS Status code.

Current MHHS design does not cater for the re-connection of an MPAN that has previously been dis-connected​

Under current operation this is allowed for via a Manual amendment request by the LDSO (Covered by BSCP604) where the MPAN has not been Registration De-activated

**Proposed solution**

​Update to BP007 (Disconnection) to show the flows where an MPAN is re-connected ​

Update to BRS003 to add requirement for Registration Service triggering the IF-009 and IF-050 to inform of a re-connection​

Update to BRS004 to add requirement for Suppliers receiving PUB-009 [MPANReconnection]​

Update DES-138 to add new [MPANReconnection] event code to IF-009​

Update to Swagger to add IF-009 MPANReconnection event code variant to Swagger.

<a id="din-789"></a>

### DIN-789: Floating Point number regexes

**Raised:** 22/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-673 &middot; **Cited in specs:** -

**Issue (as notified)**

DIN 267 inadvertently updated regexes to a pattern which does not align to the agreed format as of Technical Design Working Group Work-Off Issue D-0408th November 2022. The regexes need to align to what was agreed.

**Proposed solution**

Update regex patterns for the following data types: DT-016, DT-022, DT-023, DT-024, DT-025, DT-030, DT-031, DT-032, DT-033

<a id="din-790"></a>

### DIN-790: Number regex - DI-123

**Raised:** 22/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-791 &middot; **Cited in specs:** -

**Issue (as notified)**

Update regex patterns for the following data type: DI-123

**Proposed solution**

Update regex patterns for the following data type: DI-122

<a id="din-791"></a>

### DIN-791: Number regex - DI-123

**Raised:** 22/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-790 &middot; **Cited in specs:** -

**Issue (as notified)**

Update regex patterns for the following data type: DI-123

**Proposed solution**

Added regex patterns for the following data type: DI-123 to use the following pattern: ^\\d{4,4}$

<a id="din-792"></a>

### DIN-792: Number regex - DI-123

**Raised:** 22/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-790, DIN-791 &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline)

**Issue (as notified)**

Update regex patterns for the following data type: DI-123

**Proposed solution:** as the issue description above.

<a id="din-797"></a>

### DIN-797: Capitalisation in Swagger

**Raised:** 24/11/2023 &middot; **Release:** Interim Release 2.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, E2E Architecture Document &middot; **Cited in specs:** SubmitEvents 1.7

**Issue (as notified)**

E2E001 Architecture document will be updated to reflect the adherence to case sensitivity on the inbound messages, and the removal of the statement in Swagger relating to case insensitivity.

**Proposed solution**

Updating of the Swagger and E2E001 to align to Open API standards in relation to case sensitivity. The Section in the E2E001 is 4.4.3 and Swagger its the removal of a comment at the top of swagger file

<a id="din-798"></a>

### DIN-798: Capitalisation in Swagger

**Raised:** 24/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, E2E Architecture Document &middot; **Cited in specs:** SubmitEvents 1.7

**Issue (as notified)**

E2E001 Architecture document will be updated to reflect the adherence to case sensitivity on the inbound messages, and the removal of the statement in Swagger relating to case insensitivity.

**Proposed solution**

Updating of the Swagger and E2E001 to align to Open API standards in relation to case sensitivity. The Section in the E2E001 is 4.4.3 and Swagger its the removal of a comment at the top of swagger file

<a id="din-799"></a>

### DIN-799: Capitalisation in Swagger

**Raised:** 24/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger E2E001 Architecture Document &middot; **Cited in specs:** SubmitEvents 2.3.1; SubmitEvents 1.7

**Issue (as notified)**

E2E001 Architecture document will be updated to reflect the adherence to case sensitivity on the inbound messages, and the removal of the statement in Swagger relating to case insensitivity.

**Proposed solution**

Updating of the Swagger and E2E001 to align to Open API standards in relation to case sensitivity. The Section in the E2E001 is 4.4.3 and Swagger its the removal of a comment at the top of swagger file

<a id="din-801"></a>

### DIN-801: ECS Reports Inconsistency with Swagger

**Raised:** 27/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** ECS-Reports 1.7; ECS-Reports (inline)

**Issue (as notified)**

Inconsistency between ECS Reports Catalogue and Swagger:

REP-002B -- R027 and R013 - Distributor and GSP blocks appear to be missing from REP-002B in Swagger.<br>
REP-003 -- R024 contains DI-496 in the ECS reports, but in Swagger it contains DI-307.<br>
REP-003 -- R9017 contains correctAndUncorrectComponent does not contain block R018 in the name.<br>
REP-004 -- R025 and R026 should have parent of R009 according to ECS catalogue, but Swagger has these defined with no parent.<br>
REP-006 -- R003 contains R033. R033 should have DI-496, 374, 359, and 360, but in Swagger, contains 307, 374, 359 & 360.<br>
REP-006 -- R051 says parent is R032 in ECS reports catalogue, but R051 does not appear in the Swagger in R032. As a result, R106 or R107 which should be part of R051 is missing.<br>
REP-009 -- The R013 block contains R016 in Swagger, but in the ECS Catalogue, this is R013 &gt; R068.<br>
REP-900 -- R900-03 contains DI-345 in Swagger, when it should contain DI-612. Also marked incorrectly as required.

**Proposed solution**

Inconsistency between ECS Reports Catalogue and Swagger. For all items below, Swagger is to be updated to align with the ECS Reports Catalogue:

REP-002B -- R027 and R013 - Distributor and GSP blocks are missing from REP-002B in Swagger. Add missing blocks.<br>
REP-003 -- R024 contains DI-496 in the ECS reports, but in Swagger it contains DI-307. Update to DI-496.<br>
REP-003 -- R9017 contains correctAndUncorrectComponent does not contain block R018 in the name. Update naming.<br>
REP-004 -- R025 and R026 should have parent of R009 according to ECS catalogue, but Swagger has these defined with no parent. Update Swagger to align.<br>
REP-006 -- R003 contains R033. R033 should have DI-496, 374, 359, and 360, but in Swagger, contains 307, 374, 359 & 360. Update to DI-496.<br>
REP-006 -- R051 says parent is R032 in ECS reports catalogue, but R051 does not appear in the Swagger in R032. As a result, R106 or R107 which should be part of R051 is missing. Add the missing blocks to align.<br>
REP-009 -- The R013 block contains R016 in Swagger, but in the ECS Catalogue, this is R013 &gt; R068. Update R013 in Swagger to contain R068.<br>
REP-900 -- R900-03 contains DI-345 in Swagger, when it should contain DI-612. Also marked incorrectly as required. Update Swagger to use DI-612.

<a id="din-803"></a>

### DIN-803: Naming standards are inconsistently applied in ECS reports catalogue for nested structures and lists.

**Raised:** 27/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ECS Reports Catalogue &middot; **Cited in specs:** ECS-CommonBlocks 1.7

**Issue (as notified)**

Naming standards are inconsistently applied in ECS reports catalogue for nested structures and lists, meaning it you have blocks that contain blocks with the same name, as there is no naming mechanism to easily link nested block name to contains, or back to ECS reports catalogue.

**Proposed solution**

Implement a new naming standard for ECS reports catalogue for nested structures and lists.

<a id="din-805"></a>

### DIN-805: Examples in swagger incorrectly resolved if have a leading 0

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.7

**Issue (as notified)**

Sims & Ems noted that the example for DI-123-SSC was resolving to the value 83 when in fact it should be 0123.

**Proposed solution**

Tracked down a bug in swaggerhug, doesn't like leading zero on non-string delimted examples. Work around is to string delimit. Also added regular expression pattern - ^\\d{4,4}$.

<a id="din-808"></a>

### DIN-808: IF-007 EnergisationStatusChange/Failure CustomBlocks missing required attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Missing required (mandatory) attribute in object (B025 and B040)

**Proposed solution**

Swagger update for inclusion of missing attribute in IF-007. This was adding B025 block as required block in the EnergisationStatusChnage variant of IF-007 and adding B040 block as a required block in the EnergisationStatusFailure variant of IF-007.

<a id="din-809"></a>

### DIN-809: IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Missing required (mandatory) attribute in object (R0 and B025)

**Proposed solution**

Swagger update for inclusion of missing attribute in IF-008. This was adding R0 block as required block in the Common block of IF-008 and adding B025 block as a required block in the CustomBlock of IF-008.

<a id="din-810"></a>

### DIN-810: IF-004 common block M0 required attribute is missing

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Missing required attribute in object

**Proposed solution**

Swagger update for inclusion of missing attribute M0 in the required common block in IF-004

<a id="din-813"></a>

### DIN-813: IF-015 incorrect required Custom Block

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

There is no customblock on IF-015

**Proposed solution**

Swagger update for removal of custom block in IF-015, as there is no CustomBlock on IF-015.

<a id="din-814"></a>

### DIN-814: IF-045 incorrect name on Custom block

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

For IF-045 the validation is failing due to the Custom Block. The required property name is ‘CustomBlock’ but the actual name is ‘IF-045-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

**Proposed solution**

Swagger update for incorrect name of custom block in IF-045, this has been renamed to CustomBlock.

<a id="din-815"></a>

### DIN-815: DI-838-Supplier-Proposed-Consent-Granularity requires a null enum

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

This is to match nullable:true from DES-138.

**Proposed solution**

Swagger update for DI-838 to allow null in the enumerated list of values.

<a id="din-816"></a>

### DIN-816: IF-001 Custom Block missing addtional properties false attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

IF-001 Custom Block missing addtional properties false attribute

**Proposed solution**

Swagger update for inclusion of missing attribute in IF-001

<a id="din-818"></a>

### DIN-818: IF-014 Payload does not implement B900 block correctly to align with IF-021.

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

IF-014 should contain a B900 block, not a B900 array. This change was made in IR5 for IF-021, but was only applied to IF-014 in IR6. This DIN is to align with IF-021 for IR5 and ensure that B900 used, not an array of B900's.

**Proposed solution**

Swagger update to IF-014 to align with IR6 implementation

<a id="din-819"></a>

### DIN-819: Typo in event code for REP-004

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, ECS Report &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

In REP-004, the eventCode = [SuplierDemandTakeReport], and supplier is spelt incorrectly. This needs to be updated in both the ECS reports catalogue and Swagger

**Proposed solution**

Update REP-004 and Swagger the eventCode = [SuplierDemandTakeReport], and supplier is spelt incorrectly.

<a id="din-820"></a>

### DIN-820: IF-041 contains B06465list that uses anyOf when this should be oneOf B064 or B065 to align with DES-138.

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

IF-041 contains B06465list that uses anyOf when this should be one of either B064 or B065 to align with DES-138. This needs to be updated so that this list contains wither a B064 list OR B065 list, not both / either.

**Proposed solution**

Swagger update to align IF-041 to DES-138. Any of has been removed from the Swagger.

<a id="din-821"></a>

### DIN-821: IF-041 contains B064/65 list that uses anyOf when this should be oneOf B064 or B065 to align with DES-138.

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-820 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-041 contains B064/65 list that uses anyOf when this should be one of either B064 or B065 to align with DES-138.

**Proposed solution**

Swagger is aligned to DES-138 to allow one or both B064 and B065.

<a id="din-822"></a>

### DIN-822: IF-007 EnergisationStatusChange/Failure CustomBlocks missing required attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

Missing required attribute in object (B025 and B040 respectively are missing from IF-007 EnergisationStatusChange/Failure CustomBlocks.

**Proposed solution:** as the issue description above.

<a id="din-823"></a>

### DIN-823: IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute

**Proposed solution**

Swagger update for inclusion of missing attribute in IF-008 - IF-008 EnergisationStatusChange, common block for R0 and CustomBlocks for B025 block missing required attribute

<a id="din-824"></a>

### DIN-824: IF-004 common block M0 required attribute is missing

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-004 common block M0 required attribute is missing

**Proposed solution**

IF-004 common block M0 required attribute is missing, so this has been added in the Swagger.

<a id="din-825"></a>

### DIN-825: IF-024 missing required attributes in blocks

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-881 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF024 SN-Vacant CustomBlock required B057<br>
IF024 SN-NoComms CustomBlock required B057<br>
IF024 SNRemoteEnabled CustomBlock required B057, B069<br>
IF024 SNSupplierAC CustomBlock required B057, B058

**Proposed solution**

Swagger update for inclusion of missing attribute in IF-024

IF024 SN-Vacant CustomBlock required B057<br>
IF024 SN-NoComms CustomBlock required B057<br>
IF024 SNRemoteEnabled CustomBlock required B057, B069<br>
IF024 SNSupplierAC CustomBlock required B057, B058

<a id="din-827"></a>

### DIN-827: IF-015 incorrect required Custom Block

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

There is no customblock on IF-015, so this has been removed from this Interface on Swagger.

**Proposed solution:** as the issue description above.

<a id="din-828"></a>

### DIN-828: IF-045 incorrect name on Custom block

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

For IF-045 the validation is failing due to the Custom Block. The required property name is ‘CustomBlock’ but the actual name is ‘IF-045-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock.

**Proposed solution**

For IF-045 the validation is failing due to the Custom Block. The required property name is ‘CustomBlock’ but the actual name is ‘IF-045-CustomBlock’ so Swagger needs to be updated to align to be CustomBlock. This change has been made in Swagger.

<a id="din-829"></a>

### DIN-829: DI-838 and DI-017 - require an N - No Consent enum

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline)

**Issue (as notified)**

DI-838-Supplier-Proposed-Consent-Granularity and DI-017 Consent Granularity requires an N - No Consent enum in the list of allowable values. DI-838 needs to be Mandatory no nulls

**Proposed solution**

Swagger updated so that DI-838-Supplier-Proposed-Consent-Granularity and DI-017 Consent Granularity includes N - No Consent in the list of allowable values. DI-838 updated to be Mandatory no nulls

<a id="din-830"></a>

### DIN-830: IF-001 Custom Block missing addtional properties false attribute

**Raised:** 29/11/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

IF-001 Custom Block missing addtional properties false attribute

**Proposed solution**

IF-001 Custom Block missing addtional properties false attribute. Swagger updated to include this.

<a id="din-831"></a>

### DIN-831: DI-120 Additional Information should be mandatory nullable

**Raised:** 30/11/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-689 &middot; **Cited in specs:** -

**Issue (as notified)**

DI-120 was made non nullable in IR5.1 in Swagger. This needs to be corrected so that DI-120 is used in multiple places and needs to be mandatory nullable.

**Proposed solution**

Make DI-120 Additional Information Mandatory nullable in Swagger to align with DES-138.

<a id="din-832"></a>

### DIN-832: [MeterUpdate]) to be added to data item B039 heading for IF-006

**Raised:** 01/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, DES138 &middot; **Related:** DIN-840 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IF-005/IF-006 both contain data item B039, however a difference exists in the header. IF-005 contains "Optional for Event [MeterHistoryUpdate] & [MeterUpdate])" whereas the IF-006 contains only "Optional for Event [MeterHistoryUpdate])

**Proposed solution**

DES-138 and Swagger updated to include [MeterUpdate] as Optional for B039 in IF-006.

<a id="din-836"></a>

### DIN-836: New swagger file ErrorCodes to describe MHHS error messages

**Raised:** 04/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger E2E001 Architecture Document &middot; **Related:** MHHS-DIN-835, 882 &middot; **Cited in specs:** ResponseCodes 1.7

**Issue (as notified)**

New swagger file (Response Codes schema) to capture all message and error codes from DES138.

**Proposed solution:** as the issue description above.

<a id="din-840"></a>

### DIN-840: [MeterUpdate]) to be added to data item B039 heading for IF-006

**Raised:** 01/12/2023 &middot; **Release:** Interim Release 5.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN-832 &middot; **Cited in specs:** -

**Issue (as notified)**

IF-005/IF-006 both contain data item B039, however a difference exists in the header. IF-005 contains "Optional for Event [MeterHistoryUpdate] & [MeterUpdate])" whereas the IF-006 contains only "Optional for Event [MeterHistoryUpdate])

**Proposed solution**

DES-138 and Swagger updated to include [MeterUpdate] as Optional for B039 in IF-006.

<a id="din-842"></a>

### DIN-842: REP901, Common Block and Compression

**Raised:** 06/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ESC Report, Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

Other REPs have the DIP Distribution Pattern and Report Format defined. This is not the case for the REP900 and REP901<br>
Other REPs have the Routing Rules defined. This is not the case for the REP900 and REP901

**Proposed solution**

For REP-900 and REP-901

Add Distribution Pattern: A<br>
Add report format: JSON

Add routing rules. Updated schema for Swagger to include compressed schema information as per other ECS reports.

<a id="din-843"></a>

### DIN-843: Add RCP0000 to DES138 and Swagger as a valid a response code

**Raised:** 07/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN-835,836, 882 &middot; **Cited in specs:** ResponseCodes 1.7

**Issue (as notified)**

A 'success'response code is required for MPs to provide a valid L3 response.

**Proposed solution**

RCP0000 added to DES138 and Swagger as a valid a response code.

<a id="din-844"></a>

### DIN-844: Standardisation of Interfaces within the Smart Data Services

**Raised:** 07/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** MHHSP-BP017- Optional SDS MDR Standard Interactions BRS017 DES138 Swagger E2E001 Architecture Document &middot; **Cited in specs:** DataTypes 1.7; DataTypes (inline); Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline); SubmitEvents 1.7; SubmitEvents (inline)

**Issue (as notified)**

This CR seeks to avoid cost and inconsistency in the design by adding OPTIONAL standardised messages to support the Meter Data Retriever SDS sub-role. Parties would be able to choose to implement this or come to bilateral arrangements as currently designed.

Standardisation can be achieved by adding additional routing to current DIP messages and creating variants of existing messages.

**Proposed solution**

Updated Business Requirements for parties (SDS/MDR) wishing to take advantage of the standard messages (BRS017)<br>
Updated Business Process Diagram (BP017)<br>
Updated Message Structures in DES-138 for IF-061, 062, 063, 064, 065. Updated Swagger to align with DES-138 and add new Interfaces.

Updated E2E Solution Architect Document

<a id="din-845"></a>

### DIN-845: REP900 “List of MPANs” field should be mandatory

**Raised:** 12/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ECS Report &middot; **Cited in specs:** DataCatalogue 1.8.1; DataCatalogue 1.7; DataCatalogue (inline); ECS-CommonBlocks 1.7; ECS-CommonBlocks (inline)

**Issue (as notified)**

The REP900 “List of MPANs” field. It is currently optional in the REP900, and should be mandatory.<br>
We also believe that Zero should be added as a chargeType.

**Proposed solution**

REP900 Changes<br>
DI-566 ‘List of MPANs on Site’ to be made a mandatory field to enable receivers of the REP900 to correctly identify the MPANs associated to a site. The population of this field is essential to allow the supplier to know what MPANs the DUoS invoice relates to, enabling them to validate the invoice<br>
Update to the possible values for DI-596 ‘Charge Type’ to include ZERO, and format all possible values to CAPS. Additional chargeType values have been added to DI-596 in both DES-138 and Swagger.

<a id="din-846"></a>

### DIN-846: B050 consumptionComponentClassID property inconsistency between ECS reports catalogue and Swagger

**Raised:** 13/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline)

**Issue (as notified)**

B050 consumptionComponentClassID property inconsistency between ECS reports catalogue and Swagger. In the ECS reports catalogue, in IR2 and IR5 this is an INT3, min 100 and max 999. This was correct in Swagger 1.2, but in Swagger 1.5, this has reverted to a String3 with min / max values of 3, so does not align to ECS reports catalogue.

**Proposed solution**

Update Swagger to align with ECS reports catalogue for B050 consumptionComponentClassID to be an Integer.

<a id="din-849"></a>

### DIN-849: Change B099 to be a single block rather than a list in IF-035

**Raised:** 14/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger DES-138 &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

In IF035 SDS-MDROutcome variant, make B099 a single block in the swagger rather than a list.

**Proposed solution**

Swagger updated so that for IF035 SDS-MDROutcome variant, B099 is a single block in the swagger rather than a list.

<a id="din-853"></a>

### DIN-853: Addition of new RetroSpective Date Validation Rules following DRG Review & Sign Off

**Raised:** 14/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 &middot; **Cited in specs:** ECS-CommonBlocks 1.7.1; ECS-Reports 1.7.1

**Issue (as notified)**

Amended IF-025 Validation rules for SSC& Profile Class Eff From Date to include Migration Date per reviewed & agreed RetroDates PPT. No changes rquired to any other data items as a result of RetroDates Functionality.

**Proposed solution**

Amended IF-025 Validation rules for SSC& Profile Class Eff From Date to include Migration Date in DES138.

<a id="din-854"></a>

### DIN-854: DI-085 GUID definition

**Raised:** 15/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Cited in specs:** DataCatalogue 1.7

**Issue (as notified)**

DI-085 GUID definition does not align with Industry definition of a GUID ie, 8 HEX, 4x3 HEX, then 12 HEX, but rather, this refers to an SME GUID that is not a true GUID but rather a EUI base 64 address, akin to an IP v6 address. Need to update the example so that DI-085 provides clarity on whether HEX values are included.

**Proposed solution**

Update example in the DI-085 property to align with a EUI base 64 address, akin to an IP v6 address.

<a id="din-857"></a>

### DIN-857: Ensure all enumerated types have obfuscated values (where needed) (IR 5.3 Release)

**Raised:** 18/12/2023 &middot; **Release:** Interim Release 5.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Ensure all enumerated type that are obfuscated contain the obfuscated value in the enumerated list. This change affects the following:<br>
IF-035<br>
DI-979 Response Code<br>
DI-800 Service Provider Appointment Scenario<br>
DI-838 Supplier Proposed Consent Granularity<br>
DI-126 Traditional Fall Back Read Frequency<br>
IF-036<br>
DI-017 Consent Granularity

Obfuscated DIP IDs wil be 9999999999 as the regex dictates it needs to be a 10 character numeric string

**Proposed solution**

Updated all enumerated type that are obfuscated contain the obfuscated value in the enumerated list.

This change affects the following:<br>
IF-035<br>
DI-979 Response Code<br>
DI-800 Service Provider Appointment Scenario<br>
DI-838 Supplier Proposed Consent Granularity<br>
DI-126 Traditional Fall Back Read Frequency<br>
IF-036<br>
DI-017 Consent Granularity

<a id="din-858"></a>

### DIN-858: Ensure all enumerated types have obfuscated values (where needed) (IR 7 Release)

**Raised:** 18/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline)

**Issue (as notified)**

Ensure all enumerated type that are obfuscated contain the obfuscated value in the enumerated list. This change affects the the following:<br>
IF-035<br>
DI-979 Response Code<br>
DI-800 Service Provider Appointment Scenario<br>
DI-838 Supplier Proposed Consent Granularity<br>
DI-126 Traditional Fall Back Read Frequency<br>
IF-036<br>
DI-017 Consent Granularity

Obfuscated DIP IDs wil be 9999999999 as the regex dictates it needs to be a 10 character numeric string

**Proposed solution:** as the issue description above.

<a id="din-859"></a>

### DIN-859: REP900 invoice

**Raised:** 20/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger MHHSP - ERI011B - ECS Reports - External &middot; **Cited in specs:** ECS-CommonBlocks 1.7; ECS-CommonBlocks (inline); ECS-Reports 1.7; ECS-Reports (inline)

**Issue (as notified)**

Currently, the REP900 has one or many invoices for each site / invoice data (R900-05 level). This needs to be updated so that the REP900 contains one or many combinations of site and invoice data (R900-04 level).

Currently a single D2021 is sent to a supplier containing all their HH invoices produced on that billing day.

**Proposed solution**

Correct the REP900 record hierarchy to:<br>
Clarification of the record hierarchy to enable the inclusion of multiple invoices on a single REP900<br>
R900-01 Distributor Info - a single Distributor on a REP900<br>
R900-02 Supplier Info - a single Supplier on a REP900<br>
&gt; R900-03 Site Info<br>
&gt; R900-04 Invoice Data - one or many combinations of Site and Invoice Data<br>
&gt;&gt; R900-05 Invoice Lines - one or many invoice lines for each combination of Site and Invoice Data

<a id="din-860"></a>

### DIN-860: Clarification on Webhook callback responses

**Raised:** 21/12/2023 &middot; **Release:** Interim Release 5.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger E2E Architecture &middot; **Cited in specs:** -

**Issue (as notified)**

At present the webhook callbacks are limited in their responses to 200 & 207. The extent of the responses needs to align with the other DIP APIs

**Proposed solution**

Aligning participant systems with the DIP in terms of HTTP responses, added in a standard set of response codes to be used in the Swagger. Also described are how HTTP responses received from the DIP should be interpreted, and what HTTP responses the DIP is expecting back from participants webhooks in the E2E Architecture document.

<a id="din-861"></a>

### DIN-861: Clarification on Webhook callback responses

**Raised:** 21/12/2023 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger E2E001 Architecture Document &middot; **Cited in specs:** SubmitEvents 2.3.1; SubmitEvents 1.7

**Issue (as notified)**

At present the webhook callbacks are limited in their responses to 200 & 207. The extent of the responses needs to align with the other DIP APIs

**Proposed solution**

Aligning participant systems with the DIP in terms of HTTP responses, added in a standard set of response codes to be used in the Swagger. Also described are how HTTP responses received from the DIP should be interpreted, and what HTTP responses the DIP is expecting back from participants webhooks in the E2E Architecture document.

<a id="din-862"></a>

### DIN-862: REP901 missing event code

**Raised:** 02/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** ESC Report, Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

The eventcode on REP-901 need correcting to [DUoSEmbeddedLDSOAggInvData] &<br>
[DUoSSupplierAggInvData] (or do we have two reports?)

**Proposed solution**

Update the following REP-901 data items as follows [DUoSEmbeddedLDSOAggInvData] & [DUoSSupplierAggInvData] to ensure that ECS reports align with naming standards and ensure that Swagger aligns with ECS reports catalogue.

<a id="din-864"></a>

### DIN-864: CR024 - Update of two data items

**Raised:** 08/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline); RealCommonBlocks 1.7; RealCommonBlocks (inline)

**Issue (as notified)**

As flagged at the last DAG and in our email on 21 Dec, RECCo believes there are two incorrect data items in the MHHS design:<br>
Manufacturer Code should be Manufacturers Make and Type<br>
CSS Registration Request Id should be CSS Registration Id.<br>
We believe failure to correct these data item in line with approved CR024 (particularly the CSS Registration Id) may lead to parties including the wrong data items within their design, impacting testing outcomes (both SIT and Qualification) and leading to operational  issues post go live.

**Proposed solution**

Update the names of both data items in the Swagger and DES138, in the relevant areas.

<a id="din-866"></a>

### DIN-866: DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD

**Raised:** 16/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-880 &middot; **Cited in specs:** DataCatalogue 1.7; DataCatalogue (inline)

**Issue (as notified)**

DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD

**Proposed solution**

DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD. Swagger updated to align.

<a id="din-870"></a>

### DIN-870: IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138

**Raised:** 17/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138 - which identifies this variant of a copy of the variants DSAppAccepted and MSAppAccepted

**Proposed solution**

Swagger 1.7 IF-035-IMS-SendMTD: should be updated to include B070, B071 and B019 as optional fields in this variant.

<a id="din-871"></a>

### DIN-871: Changes to E2E SA doc & Swagger for replay message version support

**Raised:** 17/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** E2E001 Architecture Document Swagger &middot; **Cited in specs:** SubmitEvents 1.7

**Issue (as notified)**

The E2E SA doc (& swagger) needs to be updated to include message version support for replay

**Proposed solution**

E2E SA document include a description on message versioning for message replay. This includes changes to section 4.9 and 8.5.2 of the E2E001 design document, removal of section 5.5 (it has been combined into section 4.9). Also updates to Swagger to add version in the MessageRequest object.

<a id="din-874"></a>

### DIN-874: Consent Granularity not nullable and N - no consent

**Raised:** 23/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN-829 &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

Implement DIN-829 in 5.x swagger and update DES138 accordingly

**Proposed solution**

Swagger/ DES138 updated so that DI-838-Supplier-Proposed-Consent-Granularity and DI-017 Consent Granularity includes N - No Consent in the list of allowable values. DI-838 updated to be Mandatory no nulls. DI-838 description updated to align with the data item name in Swagger.

<a id="din-875"></a>

### DIN-875: Swagger objects and descriptions are missing

**Raised:** 23/01/2024 &middot; **Release:** Interim Release 8 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** ECS-CommonBlocks 1.8; ECS-CommonBlocks (inline); RealCommonBlocks 1.8

**Issue (as notified)**

Missing \`type: object\` - for the following blocks B079, B080, B081, B082, B083, B090, B091<br>
\- Missing \`description: ...’ object for R901-08<br>
\- Incorrect description<br>
\- IF-004-Payload08, IF-006-MeterRemoval.CustomBlock, IF-006-MeterExchange.CustomBlock

**Proposed solution**

Missing \`type: object\` - for the following blocks - B075, B076, B079, B080, B081, B082, B090, B091<br>
\- Missing \`description: ...’ object for R901-08<br>
\- Incorrect description<br>
\- IF-004-Payload08, IF-006-MeterRemoval.CustomBlock08, IF-006-MeterExchange.CustomBlock08

Update Swagger to fix above issues.

<a id="din-878"></a>

### DIN-878: IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138

**Raised:** 17/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-870 &middot; **Cited in specs:** -

**Issue (as notified)**

IMS-SendMTD variant for IF-035 does not contain properties B070, B071 and B019 to align with DES-138 - which identifies this variant of a copy of the variants DSAppAccepted and MSAppAccepted

**Proposed solution**

Updated Swagger IF-035-IMS-SendMTD: to include B070, B071 and B019 as optional fields in this variant

<a id="din-879"></a>

### DIN-879: Change B099 to be a single block rather than a list in IF-035

**Raised:** 14/12/2023 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, DES138 &middot; **Related:** DIN-849 &middot; **Cited in specs:** -

**Issue (as notified)**

In IF035 SDS-MDROutcome variant, make B099 a single block in the swagger rather than a list.

**Proposed solution**

Updated Swagger IF035 SDS-MDROutcome variant, and made B099 a single block rather than a list. This has also necessitated in an update to DES138 to the routing information for IF-035.

<a id="din-880"></a>

### DIN-880: DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD

**Raised:** 24/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-866 &middot; **Cited in specs:** -

**Issue (as notified)**

DI-059 Contains “MAIN” in DI-059-Meter-Type enum, should be MAIN\_ to align with ISD

**Proposed solution**

Updated “MAIN” in DI-059-Meter-Type enum in swagger, to be "MAIN\_" to align with ISD

<a id="din-881"></a>

### DIN-881: IF-024 missing required attributes in blocks

**Raised:** 24/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-825, DIN-811 &middot; **Cited in specs:** -

**Issue (as notified)**

IF024 SN-NoComms CustomBlock required B057<br>
IF-024-SN-RemoteDisabled required B069, B057

**Proposed solution**

Update swagger with the following:<br>
IF024 SN-Vacant CustomBlock required B057<br>
IF024 SN-NoComms CustomBlock required B057<br>
IF024 SNRemoteEnabled CustomBlock required B057, B069<br>
IF024 SNSupplierAC CustomBlock required B057, B058

<a id="din-882"></a>

### DIN-882: New swagger file ErrorCodes to describe MHHS error messages and updates to error messages in DES138

**Raised:** 24/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN-835,836, 843 &middot; **Cited in specs:** -

**Issue (as notified)**

New swagger file (Response Codes schema) to capture all message and error codes from DES138 including RCP0000 (Message Success) and the following error codes:<br>
Error Code Error Text<br>
MSG1013 Invalid CertifcateIssuerName<br>
MSG1014 Certificate has expired<br>
MSG1039 Invalid MPAN<br>
MSG5001 Internal server error<br>
MSG5002 No data contained in request body<br>
MSG5003 Unable to determine correlationId requirement. Server configuration error or sender request error<br>
MSG5004 Internal server error.Payload not processed

**Proposed solution**

New swagger file (Response Codes schema) to capture all message and error codes from DES138<br>
DES138 updated with RCP0000 (Message Success) and the following error codes:<br>
Error Code Error Text<br>
MSG1013 Invalid CertifcateIssuerName<br>
MSG1014 Certificate has expired<br>
MSG1039 Invalid MPAN<br>
MSG5001 Internal server error<br>
MSG5002 No data contained in request body<br>
MSG5003 Unable to determine correlationId requirement. Server configuration error or sender request error<br>
MSG5004 Internal server error.Payload not processed

<a id="din-886"></a>

### DIN-886: Addition of 905 existing meter listing block to all events in IF-006

**Raised:** 26/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7; Interfaces-EventCodes (inline)

**Issue (as notified)**

Add B905 (existing meter listing) block for all IF-006 event codes in Swagger

**Proposed solution:** as the issue description above.

<a id="din-887"></a>

### DIN-887: Addition of 905 existing meter listing block to all events in IF-006

**Raised:** 26/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Add B905 (existing meter listing) block for all IF-006 event codes in Swagger

**Proposed solution:** as the issue description above.

<a id="din-888"></a>

### DIN-888: Property "type: object" missing from IF-024 variants in Swagger

**Raised:** 29/01/2024 &middot; **Release:** Interim Release 7 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7

**Issue (as notified)**

Property "type: object" missing from IF-024 variants in Swagger. This needs to be added to all variants where this is missing.

**Proposed solution:** as the issue description above.

<a id="din-889"></a>

### DIN-889: Property "type: object" missing from IF-024 variants in Swagger

**Raised:** 29/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Property "type: object" missing from IF-024 variants in Swagger. This needs to be added to all variants where this is missing.

**Proposed solution:** as the issue description above.

<a id="din-892"></a>

### DIN-892: Message Versioning Support: Create DIPMessage variant for egress

**Raised:** 31/01/2024 &middot; **Release:** Interim Release 8 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** SubmitEvents 1.8; SubmitEvents (inline)

**Issue (as notified)**

Split DipMessage in two, one for ingress (current version) and another for egress (new) in order to support multiversion messages on egress for replay/requeue

**Proposed solution**

Add new DIPEgressMessage to the swagger in order to split the incoming and outgoing APIs to allow multiversion support

<a id="din-893"></a>

### DIN-893: Regex for GSP Correction factor

**Raised:** 31/01/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataTypes 1.7.1; DataTypes (inline)

**Issue (as notified)**

We want to check if the regex is correct for GSP Group Correction Factors: ^-?\\d{1,9}\\.\\d{9}<br>
The highlighted section suggests the – is optional but GCFs are always positive. Can the regex be updated to reflect this?

**Proposed solution**

Regex update in Swagger to enforce only positive numbers.

<a id="din-894"></a>

### DIN-894: DI-123-SSC is nullable in IR7, needs to be the same in IR5.x

**Raised:** 31/01/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

B032 eg on IF-002 has property SSC which was made non nullable in 1.5.2 or 1.5.3 has been left nullable in 1.7

**Proposed solution**

Update B032 eg on IF-002 has property SSC so that it is non nullable

<a id="din-897"></a>

### DIN-897: IF-001 Change Of Supplier s0 block needs to mandatory

**Raised:** 06/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

s0 block needs to mandatory, DIN-785 missed off the S0 block, ok in 5.4 not 7. the A0 block is marked as mandatory, it should be S0. (the orignial published DIN stated this was the S1 block, this is an error, in fact it should be the s0 block)

**Proposed solution**

Minor swagger update to enforce a manadatory field

<a id="din-898"></a>

### DIN-898: REP-003 fields - Clarification Request

**Raised:** 07/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger ERI011B - ECS Reports &middot; **Cited in specs:** ECS-Reports 1.7.1

**Issue (as notified)**

DI-339 BM Unit Allocated Demand Disconnection Volume Losses should not be in the REP003 The DDE does not calculate losses separately and they are already included in DI-341 volume that sums across all CCCids including the ones for losses.

**Proposed solution**

Remove DI-339 and the DI-370 from the REP-003

Swagger update and ECS Report

<a id="din-904"></a>

### DIN-904: Missing parameters in webhook callback

**Raised:** 12/02/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-924 &middot; **Cited in specs:** -

**Issue (as notified)**

The definition in the webhook callback in swagger is missing the definition<br>
\- $ref: '#/components/parameters/CommonSignatureHeader'<br>
\- $ref: '#/components/parameters/CommonSignatureDateHeader'<br>
\- $ref: '#/components/parameters/CommonSHA256Header'<br>
\- $ref: '#/components/parameters/CommonSignatureCertifcateHeader'

**Proposed solution**

Update to swagger to include missing parameters; aligns with CoCo

<a id="din-905"></a>

### DIN-905: B033 block meterManufacturer IR7

**Raised:** 14/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-864 &middot; **Cited in specs:** RealCommonBlocks 1.7.1; RealCommonBlocks (inline)

**Issue (as notified)**

B033 block meterManufacturer was renamed to manufacturersMakeAndType it wasn't renamed in the 'required' properties

**Proposed solution**

Update B003 requried fields to include manufacturersMakeAndType

<a id="din-906"></a>

### DIN-906: Add MPO Encrypted header parameter to callback

**Raised:** 14/02/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-925 &middot; **Cited in specs:** -

**Issue (as notified)**

Add a parameter to the callback so that the MTLS cert can be authenticated by the MTLS connection. No impact on MPs, Avanade improving the secuirty handshake on the callback

**Proposed solution**

Add MPO Encrypted header parameter to callback

<a id="din-907"></a>

### DIN-907: Response codes on delete operations

**Raised:** 14/02/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-926 &middot; **Cited in specs:** -

**Issue (as notified)**

Standardise response message for successful delete operations on API calls -204 needs to have the text 'No Content' . Need to add other response codes in-line with the other APIs

**Proposed solution:** as the issue description above.

<a id="din-912"></a>

### DIN-912: Incorrect 1.7 reference in 1.5.4 swagger

**Raised:** 15/06/2024 &middot; **Release:** Interim Release 5.4 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

There was a reference to a 1.7 object from 1.5.4. module which meant the 1.5.4. swagger wasaa not resolving correctly

**Proposed solution**

Swagger rebuilt

<a id="din-915"></a>

### DIN-915: Missing swagger updates to align with DIN-801 - ECS reports REP006

**Raised:** 19/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-801, DIN-852 &middot; **Cited in specs:** DataCatalogue 1.7.1

**Issue (as notified)**

\1. DIN-801 updates not communicated - Add Supplier R015 block to REP006<br>
\2. DI-375 needs to be nullable<br>
\3. DI-364 needs to be nullable<br>
\4. DIN-852 Updates not communicated to Swagger REP-006 - R003 block

**Proposed solution**

Update Swagger to<br>
\1. Add Supplier R015 block to REP006<br>
\2. DI-375 needs to be nullable<br>
\3. DI-364 needs to be nullable<br>
\4. REP-006 - R003 block

<a id="din-919"></a>

### DIN-919: Reverse Migration - IF003 missing supplier fields

**Raised:** 22/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Data interface and Swagger correction<br>
**Artefacts:** DES138 Swagger &middot; **Related:** DIN 247, DIN 434 &middot; **Cited in specs:** Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

The MHHS-DEL961 - Migration Design Document states that IF-003 will be updated to include RevMig Incoming Supplier MPID and RevMig Incoming Supplier Effective From Date fields, however, even in the latest IR7 DES138 document these fields do not exist.

There was DIN-247 which specifically referenced these fields and the Business Rules and this was closed as supposedly captured as part of DIN-434, however, DIN-434 doesn't show these fields being implemented, and the latest DES138 doesn’t show these fields against the IF-003.

**Proposed solution**

Added B002 block to DES138 IF-003 to provide the Incoming Supplier DIP ID, MPID and Effective From Date on a Reverse Migration de-appointment. Note, all Suppliers will need to be allocated a DIP ID in advance of migration. Required fields in swagger equire update to align with DES-138

<a id="din-922"></a>

### DIN-922: IF-014 CustomBlock Required list needs updating

**Raised:** 22/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.7.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Needs to align with properties, should be B900 not B900List

**Proposed solution**

Required properties should be B900 not B900List only wrong in v7, not v5.4)

<a id="din-924"></a>

### DIN-924: Missing parameters in webhook callback

**Raised:** 12/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-904 &middot; **Cited in specs:** SubmitEvents 1.7.1

**Issue (as notified)**

The definition in the webhook callback in swagger is missing the definition<br>
\- $ref: '#/components/parameters/CommonSignatureHeader'<br>
\- $ref: '#/components/parameters/CommonSignatureDateHeader'<br>
\- $ref: '#/components/parameters/CommonSHA256Header'<br>
\- $ref: '#/components/parameters/CommonSignatureCertifcateHeader'

**Proposed solution**

Update to swagger to include missing parameters; aligns with CoCo

<a id="din-925"></a>

### DIN-925: Add MPO Encrypted header parameter to callback

**Raised:** 14/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-906 &middot; **Cited in specs:** SubmitEvents 1.7.1

**Issue (as notified)**

Add a parameter to the callback so that the MTLS cert can be authenticated by the MTLS connection. No impact on MPs, Avanade improving the secuirty handshake on the callback

**Proposed solution**

Add extra parameter the webhook callback. No impact on PPs

<a id="din-926"></a>

### DIN-926: Response codes on delete operations

**Raised:** 14/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-907 &middot; **Cited in specs:** SubmitEvents 1.7.1

**Issue (as notified)**

Standardise response message for successful delete operations on API calls -204 needs to have the text 'No Content' . Need to add other response codes in-line with the other APIs

**Proposed solution**

Swagger update to include response body on codes where they are expected. Awating details.

<a id="din-927"></a>

### DIN-927: IF-037 mandatory block for [DS\|MS]DeAppUpdate event codes

**Raised:** 23/02/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-928 &middot; **Cited in specs:** -

**Issue (as notified)**

the B010/B011 blocks are mandatory for the [DS\|MS]DeAppUpdate event codes.

**Proposed solution**

Update swagger to include required blocks for IF-037

<a id="din-928"></a>

### DIN-928: IF-037 mandatory block for [DS\|MS]DeAppUpdate event codes

**Raised:** 23/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-927 &middot; **Cited in specs:** Interfaces-EventCodes 1.7.1

**Issue (as notified)**

the B010/B011 blocks are mandatory for the [DS\|MS]DeAppUpdate event codes.

**Proposed solution**

Update swagger to include required blocks for IF-037

<a id="din-930"></a>

### DIN-930: Clarification of response codes that need an associated response body in Swagger

**Raised:** 26/02/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger, possibly E2E &middot; **Related:** MHHS-DIN-931 &middot; **Cited in specs:** -

**Issue (as notified)**

Design need to catch up with implementaton and the 400 response needs a response body for /dip-channel/{id} API

**Proposed solution**

StandardResponse is included for:<br>
201 - StandardResponse includes an array of StandardResponseBodyType<br>
207 - StandardResponse includes an array of StandardResponseBodyType<br>
400 - if the response is generated by APIM. It has a single StandardResponseBodyType contained in the StandardResponse. (APIM does not deal with individual payloads contained in a request). If the response is generated inside the DIP (L1 errors), an array of StandardResponseBodyType will be returned in the StandardResponse - one for each payload in the request.

Responses for all other Status Codes do not contain StandardResponse.

<a id="din-931"></a>

### DIN-931: Clarification of response codes that need an associated response body in Swagger

**Raised:** 26/02/2024 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** MHHS-DIN-930 &middot; **Cited in specs:** SubmitEvents 1.7.1

**Issue (as notified)**

Design need to catch up with implementaton and the 400 response needs a response body for /dip-channel/{id} API

**Proposed solution**

StandardResponse is included for:<br>
201 - StandardResponse includes an array of StandardResponseBodyType<br>
207 - StandardResponse includes an array of StandardResponseBodyType<br>
400 - if the response is generated by APIM. It has a single StandardResponseBodyType contained in the StandardResponse. (APIM does not deal with individual payloads contained in a request). If the response is generated inside the DIP (L1 errors), an array of StandardResponseBodyType will be returned in the StandardResponse - one for each payload in the request.

Responses for all other Status Codes do not contain StandardResponse.

<a id="din-941"></a>

### DIN-941: Update to DI-122 Profile Class to min length of 1, max length of 2

**Raised:** 11/10/2023 &middot; **Release:** Interim Release 7.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-720 &middot; **Cited in specs:** DataCatalogue 1.7.1; DataCatalogue (inline)

**Issue (as notified)**

Allow Profile Class (DI-122) to be provided with min length of 1 and max length of 2 in both swagger and DES138 so that, for example, either 1 or 01 are accepted.

**Proposed solution**

Update 7.1 swagger to match 5.4 for DI-122

<a id="din-942"></a>

### DIN-942: Errors in REP-901 in Swagger

**Raised:** 05/03/2024 &middot; **Release:** Interim Release 7.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** ECS-CommonBlocks 1.8; SubmitEvents 1.8

**Issue (as notified)**

Blocks R901-07 & R901-08 do not align with the defintion in ERI011B s/s. The fields chargeBand, dailyUncorrectedVolumeForChargeBand and totalVolumeChargeForChargeBand need to be removed from R901-07

**Proposed solution**

Remove chargeBand, dailyUncorrectedVolumeForChargeBand and totalVolumeChargeForChargeBand fields from R901-07

<a id="din-947"></a>

### DIN-947: Changes to Swagger to support Implementation of JSON Error Checking End Points.

**Raised:** 13/03/2024 &middot; **Release:** Interim Release 7.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** SubmitEvents 1.8

**Issue (as notified)**

Swagger to be updated to include facility for new JSON Message Error Checking End Points and response message.

**Proposed solution:** as the issue description above.

<a id="din-957"></a>

### DIN-957: Update swagger in IF-005

**Raised:** 21/03/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** Test defect 31009 DIN-963 DIN-964 &middot; **Cited in specs:** -

**Issue (as notified)**

Update swagger for events codes [MeterUpdate] and [MeterHistoryUpdate] so that B906a block is used rather than existing B906 (ie use 906a block rather than 906) . This will ensure the B034 block is optional for these events. Note, no change is required to IF-006 as this already uses 906a.

**Proposed solution:** as the issue description above.

<a id="din-959"></a>

### DIN-959: Errors in REP-901 in Swagger

**Raised:** 21/03/2024 &middot; **Release:** Interim Release 8 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** MHHS-DIN-942 &middot; **Cited in specs:** ECS-CommonBlocks 1.8; ECS-CommonBlocks (inline); SubmitEvents 1.8

**Issue (as notified)**

Blocks R901-07 & R901-08 do not align with the defintion in ERI011B s/s. The fields chargeBand, dailyUncorrectedVolumeForChargeBand and totalVolumeChargeForChargeBand need to be removed from R901-07

**Proposed solution**

Remove chargeBand, dailyUncorrectedVolumeForChargeBand and totalVolumeChargeForChargeBand fields from R901-07

<a id="din-960"></a>

### DIN-960: Changes to Swagger to support Implementation of JSON Error Checking End Points.

**Raised:** 21/03/2024 &middot; **Release:** Interim Release 8 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** MHHS-DIN-947 &middot; **Cited in specs:** SubmitEvents 1.8

**Issue (as notified)**

Swagger to be updated to include facility for new JSON Message Error Checking End Points and response message.

**Proposed solution**

Swagger updated to include facility for new JSON Message Error Checking End Points and response message

<a id="din-961"></a>

### DIN-961: Update Environment list to reflect those being delivered by Avanade

**Raised:** 22/03/2024 &middot; **Release:** Interim Release 5.5 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** -

**Issue (as notified)**

Existing list:<br>
\- PROD<br>
\- PREPROD<br>
\- SIT<br>
\- UIT<br>
\- DEV<br>
Update to add SITB

**Proposed solution**

Only SITB currently added

<a id="din-962"></a>

### DIN-962: Make MPAN optional on replay/requeue

**Raised:** 25/03/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger, E2E SA &middot; **Related:** DIN-1011 &middot; **Cited in specs:** SubmitEvents 1.8.1

**Issue (as notified)**

Removing MPAN from the mandatory list of parameters for DIP replay/requeue

**Proposed solution**

Removing MPAN from the mandatory list of parameters for DIP replay/requeue and introduce mandatory/null design pattern on input parameters

<a id="din-963"></a>

### DIN-963: Update swagger in IF-005

**Raised:** 21/03/2024 &middot; **Release:** Interim Release 7.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** Test defect 31009 DIN-964 DIN-957 &middot; **Cited in specs:** Interfaces-EventCodes 1.8; SubmitEvents 1.8

**Issue (as notified)**

Update swagger for events codes [MeterUpdate] and [MeterHistoryUpdate] so that B906a block is used rather than existing B906 (ie use 906a block rather than 906) . This will ensure the B034 block is optional for these events. Note, no change is required to IF-006 as this already uses 906a.

**Proposed solution:** as the issue description above.

<a id="din-964"></a>

### DIN-964: Update swagger in IF-005

**Raised:** 21/03/2024 &middot; **Release:** Interim Release 8 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** Test defect 31009 DIN-963 DIN-957 &middot; **Cited in specs:** Interfaces-EventCodes 1.8; Interfaces-EventCodes (inline); SubmitEvents 1.8

**Issue (as notified)**

Update swagger for events codes [MeterUpdate] and [MeterHistoryUpdate] so that B906a block is used rather than existing B906 (ie use 906a block rather than 906) . This will ensure the B034 block is optional for these events. Note, no change is required to IF-006 as this already uses 906a.

**Proposed solution:** as the issue description above.

<a id="din-965"></a>

### DIN-965: Update Environment list to include SITB

**Raised:** 22/03/2024 &middot; **Release:** Interim Release 7.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataTypes 1.8; SubmitEvents 1.8

**Issue (as notified)**

Existing list:<br>
\- PROD<br>
\- PREPROD<br>
\- SIT<br>
\- UIT<br>
\- DEV<br>
Update to add SITB

**Proposed solution**

Only SITB currently added

<a id="din-974"></a>

### DIN-974: Align webhookresponse on /statusmessage to /dip-channel

**Raised:** 02/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1012 &middot; **Cited in specs:** SubmitEvents 2.3.1; SubmitEvents 1.8.1; SubmitEvents 1.8; SubmitEvents (inline)

**Issue (as notified)**

Status messages reponses from the PP systems and the DIP need to align

**Proposed solution**

Status messages responses from the PP systems and the DIP need to align, also standard message webhook response should return a standard response body on a 400

<a id="din-977"></a>

### DIN-977: Update PROD to PRD in Environment Tag List

**Raised:** 05/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger, E2E SA &middot; **Cited in specs:** DataTypes 1.8.1

**Issue (as notified)**

Confirmation that Avanade have labeled the Production DIP environment PRD. The DT-013-EnvironmentTag will require updating: Change PROD to PRD and removed PREPROD. Add SITB

**Proposed solution**

The DT-013-EnvironmentTag will require updating: Change PROD to PRD and removed PREPROD.

<a id="din-988"></a>

### DIN-988: Migration design alignment

**Raised:** 15/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 & Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8.1

**Issue (as notified)**

DES138 requires some updates to align with the migration design documentation

**Proposed solution**

Updated IF-003 in DES138 to remove MSDeAppUdateRM & DSDeAppUpdateRM events and removed the accompanying interface note as these events are not used in the case of Reverse Migration Design. Opt In/Out matrix updated accordingly. Swagger updated.

<a id="din-989"></a>

### DIN-989: DI-596-Charge-Type - CAPAC duplicated in Enum

**Raised:** 15/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue (inline)

**Issue (as notified)**

DI-596-Charge-Type - CAPAC duplicated in Enum -one of the entries needs to be removed

**Proposed solution**

remove second CAPAC from enumerated list

<a id="din-992"></a>

### DIN-992: IF-016-ActivePowerRejected required incorrect

**Raised:** 17/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1014 &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8

**Issue (as notified)**

IF-016-ActivePowerRejected required field B900List should be B900

**Proposed solution**

Update: IF-016-ActivePowerRejected required field B900List to B900

<a id="din-995"></a>

### DIN-995: Correlation ID removed from IF-037 AppUpdate events

**Raised:** 18/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 (No swagger change reqd) &middot; **Cited in specs:** -

**Issue (as notified)**

Remove Correlation ID from AppUpdate events on IF-037

**Proposed solution**

Removed Correlation ID from AppUpdate events on IF-037

<a id="din-1007"></a>

### DIN-1007: Change request body on Validation Endpoints

**Raised:** 22/04/2024 &middot; **Release:** Interim Release 7.3 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1018 &middot; **Cited in specs:** SubmitEvents 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

Avanade have reviewed the 1.7.1. endpoints and are requesting a chnage so that they are more flexible and align to the submission API

**Proposed solution**

Avanade have reviewed the 1.7.1. endpoints and are requesting a change so that they are more flexible and align to the submission API

<a id="din-1012"></a>

### DIN-1012: Align webhookresponse on /statusmessage to /dip-channel

**Raised:** 02/04/2024 &middot; **Release:** Interim Release 7.3 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-974 &middot; **Cited in specs:** SubmitEvents 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

Status messages reponses from the PP systems and the DIP need to align

**Proposed solution:** as the issue description above.

<a id="din-1014"></a>

### DIN-1014: IF-016-ActivePowerRejected required incorrect

**Raised:** 17/04/2024 &middot; **Release:** Interim Release 7.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-992 &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

IF-016-ActivePowerRejected required field B900List should be B900

**Proposed solution:** as the issue description above.

<a id="din-1016"></a>

### DIN-1016: REP002 & REP002B require update

**Raised:** 24/04/2024 &middot; **Release:** Interim Release 7.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1017 &middot; **Cited in specs:** ECS-Reports 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

Swagger for REP-002 & REP-002B needs to be updated to reflect the defns in ERI011B.<br>
REP-002<br>
The ERI011B – ECS Reports spreadsheet has the R027 – Distributor ID as a repeating block, meaning that Suppliers will receive 1 REP-002 for each combination of Distributor and GSP Group.<br>
REP-002B<br>
Similarly the REP-002B has R009 as a repeating block

**Proposed solution**

Update swagger to reflect ERI011B

<a id="din-1017"></a>

### DIN-1017: REP002 & REP002B require update

**Raised:** 24/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1016 &middot; **Cited in specs:** ECS-Reports 1.8.1; ECS-Reports (inline); SubmitEvents 1.8

**Issue (as notified)**

Swagger for REP-002 & REP-002B needs to be updated to reflect the defns in ERI011B.<br>
REP-002<br>
The ERI011B – ECS Reports spreadsheet has the R027 – Distributor ID as a repeating block, meaning that Suppliers will receive 1 REP-002 for each combination of Distributor and GSP Group.<br>
REP-002B<br>
Similarly the REP-002B has R009 as a repeating block

**Proposed solution**

Update swagger to reflect ERI011B

<a id="din-1018"></a>

### DIN-1018: Change request body on Validation Endpoints

**Raised:** 22/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1007 &middot; **Cited in specs:** SubmitEvents 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

Avanade have reviewed the 1.7.1. endpoints and are requesting a change so that they are more flexible and align to the submission API

**Proposed solution:** as the issue description above.

<a id="din-1020"></a>

### DIN-1020: Queries from REC RTS which relate to either DES138 or ERI110B

**Raised:** 25/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** ERI011B Swagger &middot; **Related:** DIN-851 &middot; **Cited in specs:** ECS-CommonBlocks 1.8.1; ECS-CommonBlocks (inline)

**Issue (as notified)**

CD6-320 is pointing out that data item DI-218 has a different name in DES138 (Current Supplier DIP ID) and ERI011B (Daily Supplier MSID Count).<br>
CD6-323 is referring to DI-030 and DI-031 in DES138, asking what the distinction is when they have the same name<br>
CD6-325 is asking about a data item with the same name but different DI-refs in DES138 (DI-081) and ERI011B (DI-484)

**Proposed solution**

CD6-320 - DI-218 no update required not in ERI011B<br>
CD6-325 - DI-484 to be corrected to DI-081 in ERI011b - Swagger to also be updated to reflect consistant use of DI-081

<a id="din-1024"></a>

### DIN-1024: Use of Min items =1 to stop arrays with zero items

**Raised:** 26/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** Test Defect 31491 &middot; **Cited in specs:** DataCatalogue 1.8.1; DataCatalogue (inline); DataTypes 1.8.1; DataTypes (inline); RealCommonBlocks 1.8.1; RealCommonBlocks (inline)

**Issue (as notified)**

Messages are being sent with arrays with zero items in, however an array with zero items does not make sense. If minItems is set to 1, then schema validation would not allow arrays with zero items. Also, to improve data validation for nullable strings the minLength needs to be set to 1.

**Proposed solution**

Add minItems = 1 to array where a zero item array is not allowed, Add to the folllowing objects: B900<br>
B901, B902, B920, B922, B921, B903, B906, B906a, B907, B908, B910, B911, B941

<a id="din-1029"></a>

### DIN-1029: Make B032 block mandatory for [SSCandProfileClass] event in IF-025 and IF-026

**Raised:** 30/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 & Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Update Swagger and DES138 to make B032 block mandatory for [SSCandProfileClass] event in IF-025 and IF-026.

**Proposed solution:** as the issue description above.

<a id="din-1030"></a>

### DIN-1030: IF037 DSDeApp CustomBlock requires B002 block

**Raised:** 30/04/2024 &middot; **Release:** Interim Release 7.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-850 (original IR7 DIN) &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; SubmitEvents 1.8

**Issue (as notified)**

Looks as though some of the CR36 changes did not make their way into swagger: the change to include the B002 block in the IF-037 DSDeApp custom block is missing

**Proposed solution**

Update swagger so that B002 block included in the IF-037 DSDeApp custom block

<a id="din-1031"></a>

### DIN-1031: Inconsistencies between E2E & Swagger defn of Status Messages

**Raised:** 01/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataTypes 1.8.1; DataTypes (inline); SubmitEvents 1.8.1; SubmitEvents (inline)

**Issue (as notified)**

Regarding the SRB that contains empty strings (i.e. the one used to report schema validation errors), are you aware that this does not comply with the current API schema? And if so, are there any plans to either update the schema, or to change the structure of this response so that it does comply with the schema? Specifically, I’m referring to the fact that there are a number of fields in the SRB that have minimum lengths, which an empty string would violate. Similarly, none of the fields are marked as nullable, therefore replacing an empty string with an explicit null value would also violate the schema. Excluding the fields entirely also wouldn’t be an option, as some of the fields are mandatory, and this would also go against the advice in section 4.6.6.2 of the end to end architecture document (E2E001 v3.6) says that “Where a field is not written/available/optional, then a null value needs to be written”

**Proposed solution**

The standard Response body has been updated to follow the manadatroy/null design approach.

<a id="din-1032"></a>

### DIN-1032: DI-103-Configurable-Register-ID need to be alpahnumeric

**Raised:** 01/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.8.1; DataCatalogue (inline)

**Issue (as notified)**

The REGEX in Swagger for DI-103-Configurable-Register-ID which requires numeric values only, the data element should just be a string(2), as per DES-138, to allow numeric or aphla characters.

**Proposed solution**

Update Swagger so the data element is string(2) to allow for numeric and alpha characters

<a id="din-1035"></a>

### DIN-1035: IF037 DSDeApp CustomBlock requires B002 block

**Raised:** 30/04/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-850 (original IR7 DIN) DIN-1030 (7.3 DIN) &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline); SubmitEvents 1.8

**Issue (as notified)**

Looks as though some of the CR36 changes did not make their way into swagger: the change to include the B002 block in the IF-037 DSDeApp custom block is missing

**Proposed solution**

Update swagger so that B002 block included in the IF-037 DSDeApp custom block

<a id="din-1036"></a>

### DIN-1036: DI-432-Period-Metering-System-Metered-Data requires clarification

**Raised:** 09/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** DataCatalogue 1.8.1; DataCatalogue (inline)

**Issue (as notified)**

DI-432-Period-Metering-System-Metered-Data need to remove multiplier constraint

**Proposed solution**

Update swagger DI-432

<a id="din-1037"></a>

### DIN-1037: REP900 Changes

**Raised:** 10/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger/ERI011B &middot; **Cited in specs:** DataCatalogue 1.8.1; ECS-CommonBlocks 1.8.1; ECS-CommonBlocks (inline); ECS-Reports 1.8.1; ECS-Reports (inline)

**Issue (as notified)**

Changes to be made to the REP900 are:<br>
• REP900-03 to be a parent of REP900-04<br>
• Delete data item DI-563 (LDSO Billing Account Reference) as it is redundant with Site Id and Invoice Number also included in the message<br>
• Move the following data items to REP900-04 as they can all change for a site and are specific to the invoice raised:<br>
\- 612 (Site DUoS Tariff ID), 566 (List of MPANs), 567 (Misaligned multi MPAN site), 568 (Site Capacity)<br>
• Update DI-565 LDSO Billing Site ID to data type of String(30)<br>
• Add GSP Group ID to the REP900-03 site record

**Proposed solution**

Updates to Swagger & ERI011B

<a id="din-1040"></a>

### DIN-1040: Migration Deisgn: Missing B095 block in IF-003-MSDeAppRM & missing B096 block in IF-003-DSDeAppRM

**Raised:** 15/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 & Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

Ticket noticed B095 is missing from the IF-003-MSDeAppRM variant. On closer inspection the B096 is also missing from the IF-003-DSDeAppRM

**Proposed solution**

Both DES138 and the Swagger both need updating: Missing B095 block in IF-003-MSDeAppRM & missing B096 block in IF-003-DSDeAppRM

<a id="din-1041"></a>

### DIN-1041: Alignment of DES138 to message version numbers

**Raised:** 16/05/2024 &middot; **Release:** Interim Release 8.1<br>
**Artefacts:** DES138 & Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1

**Issue (as notified)**

The message version numbers in DES138 need to be aligned to the swagger versions, ie. version '011' for release 7.x. Also align IF-061/5 to the other interfaces

**Proposed solution**

Update DES138 to the correct version, update swagger for IF-061/If-062/If-063/IF-064/IF-065 to version '011' so consistent with other IFs

<a id="din-1044"></a>

### DIN-1044: IF-009-MPANReconnection has incorrect event code

**Raised:** 23/05/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.1; Interfaces-EventCodes (inline)

**Issue (as notified)**

The event code for IF-009-MPANReconnection need to be [MPANReconnection] rather than [MPANDReconnection]

**Proposed solution:** as the issue description above.

<a id="din-1047"></a>

### DIN-1047: Additional value of U for Energisation Status used during Migration

**Raised:** 04/06/2024 &middot; **Release:** Interim Release 8.1 &middot; **Change type:** Data interface correction<br>
**Artefacts:** DES138 & Swagger &middot; **Related:** DIN-934 &middot; **Cited in specs:** DataCatalogue 1.8.1; DataCatalogue (inline)

**Issue (as notified)**

Add new valid value of U - Undefined to DI-033 to allow a value to be populated during Migration. This will be updated with the actual Energisation Status at the stage the IF-036 is issued and the value has been set in Registration Service

**Proposed solution**

Add U - Undefined as an allowable value to be used for Energisation Status during Migration in DI-033 for IF-001, IF-002 and IF-033 in DES138/ swagger. Participants will be updated with the actual Energisation Status when the IF-036 is issued. Remove U as an allowable value from DI-033 in IF-007 in DES-138.

<a id="din-1055"></a>

### DIN-1055: IF-006 S0 block missing required properties

**Raised:** 12/06/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** DES-138 Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.2

**Issue (as notified)**

InterfaceID, schemaVersion & eventCode fields should be marked as required on the S0 block on the IF-006 interface

**Proposed solution**

Add required fileds to S0 blocks in all IF-006 variants - InterfaceID, schemaVersion & eventCode

<a id="din-1056"></a>

### DIN-1056: R900-04 block remove LDSOBillingSiteID from required list

**Raised:** 26/06/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** ECS-CommonBlocks 1.8.2; ECS-CommonBlocks (inline)

**Issue (as notified)**

The R900-04 block still has LDSOBillingSiteID in the required parameters - it needs to be removed

**Proposed solution**

Remove LDSOBillingSiteID from required field in R900-04

<a id="din-1068"></a>

### DIN-1068: Make the elements of the CommonBlock.S0 mandatory

**Raised:** 12/07/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** Swagger &middot; **Cited in specs:** Interfaces-EventCodes 1.8.2

**Issue (as notified)**

At present the 3 elements of the S0 block: Interface Id<br>
Schema Version<br>
Event Code are not marked as mandatory. Marking them as mandatory would block issues with missing fields at schema validation rather than causing the DIP to error

**Proposed solution**

Add required attributes to all S0 blocks to include the 3 fields (inerfaceId, eventCode & schemaVesrion). Zero impact on PPs as not a structural change

<a id="din-1072"></a>

### DIN-1072: Domestic Premise Indicator Data Type (ISD and DI-031 Data Items)

**Raised:** 22/07/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Document Correction<br>
**Artefacts:** ISD Entities Document Swagger DES-138 METH001 (SDS) METH002 (ADS) METH004 (UMSDS) METH005 (LSS) &middot; **Cited in specs:** DataCatalogue 1.8.2; DataCatalogue (inline)

**Issue (as notified)**

Both the ISD M4 Domestic Premise Indicator and DI-031 currently have a data type of Boolean but optional. Needs correcting to allow for null, T and F values.

**Proposed solution**

The ISD Data Item (Domestic Premise Indicator) in ISD Entity M4 to be updated to 'Load Shape Domestic Premise Indicator', this is to align with the DES-138 Data Item DI-031. The ISD Entity Data Item must also be updated to Character (1) optional to allow null values for Advanced Load Shapes. For clarity, acceptable values for the 'Load Shape Domestic Premises Indicator' are 'T', 'F' or 'null'. All reference tables to be updated.

UMSDS LSC has a value of null in the Domestic Premise Indicator field - this is incorrect (Unmetered should always be Non-domestic). The LSS Method Statement is correct. UMSDS Method Statement to be updated with 'F' as the LSC value associated to Unmetered. ISD Entity M17 to be updated to remove the row supporting Domestic Unmetered.

<a id="din-1077"></a>

### DIN-1077: Missing 'II' value in the enumerated field for Di-160

**Raised:** 30/07/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Technical corrrection<br>
**Artefacts:** DES-138, Swagger, ERI011B &middot; **Cited in specs:** DataCatalogue 1.8.2

**Issue (as notified)**

the 'II' run indicator value list needs to be included in the enumerated list

**Proposed solution**

There is currently a workaroind inplace by C&C where they added II to their local enumerated list, but ultimately the list should include II<br>
'- II - Interim Information<br>
\- SF Initial Settlement<br>
\- R1 First Reconciliation<br>
\- R2 Second Reconciliation<br>
\- R3 Third Reconciliation<br>
\- RF Final Reconciliation<br>
\- DR Dispute<br>
\- DF Final Dispute

<a id="din-1106"></a>

### DIN-1106: B907 Block requires mandatroy properties

**Raised:** 14/08/2024 &middot; **Release:** Interim Release 8.2 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** Defect 37835 &middot; **Cited in specs:** RealCommonBlocks 1.8.2

**Issue (as notified)**

In the IF-002 interface the B907 is required for linked MPANs. In the B907 the fields are not marked as mandatory.<br>
The issue also affects the B910, B908 & B911 blocks

**Proposed solution**

Updates to swagger to mark elements required in these blocks.

<a id="din-1113"></a>

### DIN-1113: REP-901 Error in the swagger Regex pattern

**Raised:** 03/09/2024 &middot; **Release:** Interim Release 8.3<br>
**Artefacts:** Swagger &middot; **Related:** Defect 39989 &middot; **Cited in specs:** DataTypes 1.8.3; DataTypes (inline)

**Issue (as notified)**

When producing the report for an Export tariff the following field:

Data Block: R901-08<br>
Data Item: totalVolumeChargeForChargeBand

is generating a negative number.

According to the RegEx pattern in the Schema a negative value is not allowed, despite the fact that the example value is a negative:

**Proposed solution**

Amendement to Swagger to allow for the Data Block: R901-08 Data Item: totalVolumeChargeForChargeBand to be amended to include the ability for a negative to be allowed. Update the regex pattern for DT-032-Decimal-14-2, DT-031-Positive-Decimal-2-2 and DT-033N-Decimal-15-5 (unused at present)

<a id="din-1114"></a>

### DIN-1114: Clarification On Boolean definitions

**Raised:** 03/09/2024 &middot; **Release:** Interim Release 8.3<br>
**Artefacts:** DES-138 Swagger ECS Reporting &middot; **Cited in specs:** DataCatalogue 1.8.3

**Issue (as notified)**

Following a number of Defects being raised in SIT Inconsistent applications of Boolean have been idnetified in various parts of the design. The lack of consistency is causing implementation issues for Participants

**Proposed solution**

Amend design artefacts to align with the agreed Boolean definition as per Swagger and guidance documentation.<br>
DI-021 = changes to DES-138 (IF-001 and IF-002)<br>
DI-022 = changes to DES-138 (IF-001 and IF-002)<br>
DI-030 = changes to DES-138 (IF-001, IF-013, IF-016, IF-018, IF036) and ERI011b (REP-901)<br>
DI-127 = changes to DES-138 (IF-001, IF-002, IF-018, IF-033, IF-036, IF-043, IF-044 and IF-050)<br>
DI-357 = changes to ERI011b (R003 and R003A)<br>
DI-486 = changes to ERI011b (REP-002, REP-002a and REP-002b)<br>
DI-567 = changes to ERI011b (REP-900)<br>
DI-837 = changes to DES-138 (IF-031, IF-032, IF-033, IF-034 and IF-035)

<a id="din-1115"></a>

### DIN-1115: DI-988 Replay Indicator Amend to Mandatory No Nulls to align with DIN-1114

**Raised:** 03/09/2024 &middot; **Release:** Interim Release 8.3<br>
**Artefacts:** Swagger DES-138 &middot; **Cited in specs:** DataCatalogue 1.8.3

**Issue (as notified)**

The DI-988 is currently set to Mandatory Nullable, as part of the DIN-1114 alignment would be to amend this to Mandatory no nulls

**Proposed solution**

Amend design artefacts to align with the agreed Boolean definition as per Swagger and guidance documentation.<br>
DI-021 = changes to DES-138 (IF-001 and IF-002)<br>
DI-022 = changes to DES-138 (IF-001 and IF-002)<br>
DI-030 = changes to DES-138 (IF-001, IF-013, IF-016, IF-018, IF036) and ERI011b (REP-901)<br>
DI-127 = changes to DES-138 (IF-001, IF-002, IF-018, IF-033, IF-036, IF-043, IF-044 and IF-050)<br>
DI-357 = changes to ERI011b (R003 and R003A)<br>
DI-486 = changes to ERI011b (REP-002, REP-002a and REP-002b)<br>
DI-567 = changes to ERI011b (REP-900)<br>
DI-837 = changes to DES-138 (IF-031, IF-032, IF-033, IF-034 and IF-035)

<a id="din-1119"></a>

### DIN-1119: GSP Group ID & LDSOBillingSiteID should be mandated for the R900-03 block

**Raised:** 06/09/2024 &middot; **Release:** Interim Release 8.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger &middot; **Related:** DIN-1056 &middot; **Cited in specs:** ECS-CommonBlocks 1.8.3; ECS-CommonBlocks (inline)

**Issue (as notified)**

Previously LDSOBillingSiteID was removed from the required list for the R900-4 block (DIN-1056), the required field should have been moved to the R900-03 block. GSP Group Id needs to be marked as required too.

**Proposed solution**

Update swagger to include LDSOBillingSiteID in the required field for R900-03

<a id="din-1120"></a>

### DIN-1120: Duplicate DT033

**Raised:** 09/09/2024 &middot; **Release:** Interim Release 8.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, ERI011B &middot; **Cited in specs:** DataCatalogue 1.8.3; DataTypes 1.8.3

**Issue (as notified)**

At present there are two DT-033s defined in the Data Type Catalogue: DT-033-Decimal-15-5 & DT-033-Email. DT-033 E-mail will moved to DT-036. DI-600 on the REP-900 tab is not aligned with the Data Catalogue - REP-900 DI-600 to be updated to String19.

**Proposed solution**

Swagger update DT-033-Email to DT-036-Email. ERI011B has been updated to change DT-033 to DT-036 for DI-533.

<a id="din-1123"></a>

### DIN-1123: Removal of Obfuscation for IF-035 [IMS-SendMTD] in DI-800

**Raised:** 13/09/2024 &middot; **Release:** Interim Release 8.3 &middot; **Change type:** Data interface correction<br>
**Artefacts:** Swagger, DES-138 &middot; **Cited in specs:** DataCatalogue 1.8.3; DataCatalogue (inline)

**Issue (as notified)**

Remove the obfuscation for Service Provider Appointment Scenario (DI-800) from IF-035 so that the Metering Service can distinguish a Change of Segment Appointment when no MTDs are required.

**Proposed solution**

Remove DIP obfuscation from DI-800 in IF-035
