# Tools

The server exposes 16 tools. Each tool returns Markdown text in the MCP tool
result `content[0].text`. Inputs are validated with Zod; `ShipType` values are
`1` DHL, `4` SF Express, `5` Freight Collect Account, `6` EMS, `7` E-packet,
`9` China Post, `10` FedEx IP, `25` FedExFICP, and `35` Global Standard
Shipping. Payment `PayType` values are `1` AccountPay and `2` PCBWayWebPay.

## pcb_quote

PCB manufacturing price quote. Endpoint: `POST /api/Pcb/PcbQuotation`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `Country` | string | ✓ | Country name (e.g. "UNITED STATES OF AMERICA") |
| `CountryCode` | string | ✓ | ISO country code (e.g. "US") |
| `ShipType` | number | ✓ | Carrier ID from the list above |
| `Postalcode` | string | ✓ | Postal / ZIP code |
| `City` | string | ✓ | City |
| `Length` | number | ✓ | Board length in mm, positive |
| `Width` | number | ✓ | Board width in mm, positive |
| `Qty` | number | ✓ | Quantity, integer (5-10000) |
| `Layers` | number | ✓ | Layers, integer 1-14 (1, 2, 4, 6, 8, 10, 12, 14) |

Defaulted optional fields: `BoardType` (`Single PCB`), `DesignInPanel` (`1`,
range 1-6), `Material` (`FR-4`; also Aluminum board, Rogers, HDI, Copper),
`FR4Tg` (`TG150`; TG130, TG150, TG170, S1000H TG150, S1000-2M TG170),
`Thickness` (`1.6` mm), `MinTrackSpacing` (`6/6mil`; 3/3mil, 4/4mil, 5/5mil,
6/6mil, 8/8mil), `MinHoleSize` (`0.3` mm), `SolderMask` (`Green`), `Silkscreen`
(`White`), `SilkSides` (`0`; 0, 2, 3, 4), `Goldfingers` (`No`), `SurfaceFinish`
(`HASL with lead`), `ViaProcess` (`Tenting vias`; Plugged vias, Vias not
covered), `FinishedCopper` (`1 oz Cu`), `RemoveProductNo` (`No`; Yes, Specify a
location).

Optional without defaults: `Note`, `EdgeRails`, `RouteProcess`, `InsideThickness`,
`Rogers`, `TCE`, `CopperLayer`, `CopperSolderMask`, `CopperSilkscreen`,
`GoldFingersBevelling`, `GoldPlatingType`, `GoldThickness`, `ImpedanceControl`,
`PlatedHalfHole`, `PeelableSoldermask`, `ECopperPCB`, `EResistorPCB`,
`CavityPCB`, `SemiFlexPCB`, `BackplanePCB`, `HoleCopperThickness`, `ULMaker`,
`PackageBox`, `SidePlating`, `CarbonMask`, `CustomStackup`, `Countersink`,
`HalogenFree`.

Returns pricing by build speed (Standard / Express / Economy) with build days
and optional shipping cost and DHL remote-area surcharge flag.

## smt_quote

Surface-mount technology (SMT) assembly price quote by part counts. Endpoint:
`POST /api/SMT/SMTQuotation`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `Country` | string | ✓ | Country name |
| `CountryCode` | string | ✓ | ISO country code |
| `ShipType` | number | ✓ | Carrier ID from the list above |
| `Postalcode` | string | ✓ | Postal code |
| `City` | string | ✓ | City |
| `FlexibleOption` | string | ✓ | `Turnkey`, `Kitted or Consigned`, or `Combo` |
| `BoardType` | string | ✓ | `Single pieces` or `Panelized PCBs` |
| `AssemblySide` | string | ✓ | `Top side`, `Bottom side`, or `Both sides` |
| `Qty` | number | ✓ | Quantity to assemble, integer positive |
| `UniqueParts` | number | | Number of unique parts (default 0) |
| `SMTParts` | number | | Number of SMT parts (default 0) |
| `HoleParts` | number | | Number of through-hole parts (default 0) |

## order_process

Fabrication status and completed steps for an order. Endpoint:
`POST /api/Pcb/QueryOrderProcess`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `OrderNo` | string | ✓ | PCBWay order number (e.g. "W0002AS1") |

## order_details

Full order details including PCB parameters, status, payment state, price,
delivery date, and audit result. Endpoint: `POST /api/Pcb/CheckOrderDetails`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `OrderNo` | string | ✓ | PCBWay order number |

## shipping_freight

Shipping cost quote for an order before payment. Endpoint:
`POST /api/Pcb/GetFreightByOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `OrderNo` | string | ✓ | Order number, comma-separated for joint shipment |
| `ShipType` | number | ✓ | Carrier ID from the list above |
| `Country` | string | ✓ | Country name |
| `CountryCode` | string | ✓ | ISO country code |
| `Postalcode` | string | ✓ | Postal code |
| `City` | string | ✓ | City |
| `State` | string | | State / Province |
| `AddGroupNo` | string | | Order package number when adding to a package |

## account_balance

Account cash balance, coupon value, and reward points. No arguments. Endpoint:
`POST /api/Account/QueryBalance`.

## place_order

Add a PCB order to the cart. Endpoint: `POST /api/Pcb/PlaceOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `PcbFileName` | string | ✓ | PCB file name |
| `BuildDays` | number | ✓ | Production cycle in days, integer positive, from quote response |
| `Length` | number | ✓ | Board length in mm, positive |
| `Width` | number | ✓ | Board width in mm, positive |
| `Qty` | number | ✓ | Quantity, integer positive |
| `Layers` | number | ✓ | Layers, integer 1-14 |

Defaulted optional fields: `BoardType` (`Single PCB`; Panel PCB as design,
Panel PCB by Supplier), `DesignInPanel` (`1`, range 1-6), `Material` (`FR-4`),
`FR4Tg` (`TG150`), `Thickness` (`1.6` mm), `MinTrackSpacing` (`6/6mil`),
`MinHoleSize` (`0.3` mm), `SolderMask` (`Green`), `Silkscreen` (`White`),
`SilkSides` (`0`; 0, 2, 3, 4), `Goldfingers` (`No`), `SurfaceFinish` (`HASL with
lead`), `ViaProcess` (`Tenting vias`), `FinishedCopper` (`1 oz Cu`),
`RemoveProductNo` (`No`).

Optional without defaults: `PcbFileUrl` (URL to PCB file), `DataZipFile`
(base64 encoded zip of PCB files), `Note` (order notes), `BuyerEmail` (email),
`PONumber`.

## confirm_order

Confirm orders and make payment; single order or comma-separated multiple orders.
Endpoint: `POST /api/Pcb/ConfirmOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `OrderNo` | string | ✓ | Order number(s), comma-separated for multiple |
| `PayType` | number | ✓ | Payment method: 1=AccountPay, 2=PCBWayWebPay |
| `AddGroupNo` | string | | Order package number when adding to an existing package |
| `ShipType` | number | | Carrier; required unless adding to a package |
| `Country` | string | | Country name; required unless adding to a package |
| `CountryCode` | string | | ISO country code; required unless adding to a package |
| `State` | string | | State / Province |
| `Postalcode` | string | | Postal code |
| `City` | string | | City; required unless adding to a package |
| `Addr` | string | | Delivery address; required unless adding to a package |
| `CompanyName` | string | | Company name |
| `ContactName` | string | | Contact person |
| `Tel` | string | | Phone number; required unless adding to a package |
| `BuyerEmail` | string | | Buyer email for contact |
| `Tax` | string | | Tax ID |

## cancel_order

Cancel an existing order. Endpoint: `POST /api/Pcb/CancelOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `OrderNo` | string | ✓ | Order number to cancel |

## check_tgroup_order

Awaiting-payment order package details. Endpoint:
`POST /api/Pcb/CheckTGroupOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `TGroupNo` | string | ✓ | Awaiting-payment package number (e.g. "G1278395") |

## pay_tgroup_order

Pay for an awaiting-payment order package. Endpoint:
`POST /api/Pcb/PayTGroupOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `TGroupNo` | string | ✓ | Awaiting-payment package number |
| `PayType` | number | ✓ | Payment method: 1=AccountPay, 2=PCBWayWebPay |

## cancel_tgroup_order

Cancel an awaiting-payment order package. Endpoint:
`POST /api/Pcb/CancelTGroupOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `TGroupNo` | string | ✓ | Awaiting-payment package number to cancel |

## check_group_order

Confirmed (paid) order package details. Endpoint:
`POST /api/Pcb/CheckGroupOrder`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `GroupNo` | string | ✓ | Order package number (e.g. "G378138") |

## get_countries

List supported countries. No arguments. Endpoint: `POST /api/Address/GetCountry`.

## get_states

List states / provinces for a country. Endpoint: `POST /api/Address/GetState`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `Country` | string | ✓ | Country name (e.g. "UNITED STATES OF AMERICA") |
| `CountryCode` | string | ✓ | ISO country code (e.g. "US") |

## get_cities

List cities with postal codes for a country and optional state. Endpoint:
`POST /api/Address/GetCity`.

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `Country` | string | ✓ | Country name |
| `CountryCode` | string | ✓ | ISO country code |
| `State` | string | | State / Province to filter by |
