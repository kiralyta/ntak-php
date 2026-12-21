# NTAK RMS PHP API / SDK

Welcome to my little package, that helps you make NTAK RMS requests like a boss.

Table of Contents:
- [NTAK RMS PHP API / SDK](#ntak-rms-php-api--sdk)
  - [Installation](#installation)
  - [Usage](#usage)
    - [Instances](#instances)
      - [Create an API Client Instance](#create-an-api-client-instance)
      - [Create an Order Item Instance](#create-an-order-item-instance)
      - [Create a Payment Instance](#create-a-payment-instance)
      - [Create an Order Instance](#create-an-order-instance)
    - [Item Level Discounts](#item-level-discounts)
    - [Messages (Requests)](#messages-requests)
      - [Store, Update, Destroy Order (Rendelésösszesítő)](#store-update-destroy-order-rendelésösszesítő)
      - [Close Day (Napzárás)](#close-day-napzárás)
      - [Verify (Ellenőrzés)](#verify-ellenőrzés)
  - [Enums](#enums)
    - [NTAKAmount](#ntakamount)
    - [NTAKCategory](#ntakcategory)
    - [NTAKSubcategory](#ntaksubcategory)
    - [NTAKDayType](#ntakdaytype)
    - [NTAKOrderType](#ntakordertype)
    - [NTAKPaymentType](#ntakpaymenttype)
    - [NTAKVat](#ntakvat)
    - [NTAKVerifyStatus](#ntakverifystatus)
  - [Contribution](#contribution)
    - [Run Tests](#run-tests)
  - [Last Words](#last-words)

## Installation

``` bash
composer require kiralyta/ntak-php
```

> The package requires PHP ^8.1 since it was built around PHP enums.
>
> For PHP 7, see [Natsu007/ntak-php fork](https://github.com/Natsu007/ntak-php).

## Usage

### Instances

#### Create an API Client Instance

``` php
use Kiralyta\Ntak\NTAKClient;

$client = new NTAKClient(
    taxNumber:         'NTAK client tax nr',         // without `-` chars
    regNumber:         'NTAK client registration nr',
    softwareRegNumber: 'NTAK RMS registration id',
    version:           'NTAK RMS version',
    certPath:          '/path/to/your.pem',
    testing:           false                         // whether to hit the test NTAK API
);
```

> Your ```.pem``` file is basically a concatenated file of your ```.cer``` and ```.key``` files.
>
> It is recommended to have a singleton ```NTAKClient``` instance during one request cycle. This means, you can create multiple requests with a single ```NTAKClient``` instance.

You can get the last request, response and respone time (in milliseconds) from the client.

``` php
$client->lastRequest();     // Returns an array
$client->lastResponse();    // Returns an array
$client->lastRequestTime(); // Returns an integer
```

#### Create an Order Item Instance

``` php
use Carbon\Carbon;
use Kiralyta\Ntak\Enums\NTAKAmount;
use Kiralyta\Ntak\Enums\NTAKCategory;
use Kiralyta\Ntak\Enums\NTAKSubcategory;
use Kiralyta\Ntak\Enums\NTAKVat;
use Kiralyta\Ntak\Models\NTAKOrderItem;

$orderItem = new NTAKOrderItem(
    name:             'Absolut Vodka',             // Any kind of string
    category:         NTAKCategory::ALKOHOLOSITAL, // Main category
    subcategory:      NTAKSubcategory::PARLAT,     // Subcategory
    vat:              NTAKVat::C_27,
    price:            1000,
    amountType:       NTAKAmount::LITER,
    amount:           0.04,
    quantity:         2,
    when:             Carbon::now(),

    // DRS is handled automatically
    // You don't have to manually create the DRS NTAKOrderItem with vat 0
    isDrs:            false,
    bypassServiceFee: false, // if you want to avoid adding service fee for this item, set bypassServiceFee to true

    // Item level discount (%) - defaults to null
    // null means the item inherits the order level discount
    // any other value (0 included) overrides the order level discount for this item
    discount:         50
);
```

> - [NTAKCategory](#ntakcategory)
> - [NTAKSubcategory](#ntaksubcategory)
> - [NTAKVat](#ntakvat)
> - [NTAKAmount](#ntakamount)
> - [Item Level Discounts](#item-level-discounts)

#### Create a Payment Instance

``` php
use Kiralyta\Ntak\Enums\NTAKPaymentType;
use Kiralyta\Ntak\Models\NTAKPayment;

$payment = new NTAKPayment(
    paymentType:     NTAKPaymentType::BANKKARTYA,
    total:           2000 // Total payed with this method type
);
```

> - [NTAKPaymentType](#ntakpaymenttype)

#### Create an Order Instance

``` php
use Carbon\Carbon;
use Kiralyta\Ntak\Enums\NTAKOrderType;
use Kiralyta\Ntak\Models\NTAKOrderItem;
use Kiralyta\Ntak\Models\NTAKOrder;
use Kiralyta\Ntak\Models\NTAKPayment;

$order = new NTAKOrder(
    orderType:   NTAKOrderType::NORMAL,         // You can control whether to store, update, or destroy an order
    orderId:     'your-rms-order-id',           // RMS Order ID
    orderItems:  [new NTAKOrderItem(...)],      // Array of the order items
    start:       Carbon::now()->addMinutes(-7), // Start of the order
    end:         Carbon::now(),                 // End of the order
    payments:    [new NTAKPayment(...)],        // Array of the payments

    // Take away handled automatically
    // Vat changed to 27 in all OrderItems that have a category "Helyben készített alkoholmentes ital" in case of isAtTheSpot is false
    isAtTheSpot: true,

    // Discounts and service fees are automatically managed by the package
    // You don't have to manually add the OrderItem(s) with "KEDVEZMENY" / "SZERVIZDIJ" subcategories
    // VATs are handled automatically as well: discounts and service fees are grouped by VATs (0%, 5%, 27%), rounded to whole number for each line item, as per NTAK docs
    // If you are interested in the special cases of pricing the line items and the beauties of unexpected rounding issues, check out the unit tests in PricingTests.php
    // If both discount and service fee are provided, the service fee will be calculated from the discounted total
    // The order level discount applies to every order item that does not carry its own discount
    // The following means 20% discount (defaults to 0) and 10% service fee (defaults to 0)
    discount:    20,
    serviceFee:  10,

    // Only on update / destroy
    ntakOrderId: 'your-previous-order-id'
);
```

> When you are updating / destroying an order, you need to provide (generate) a new `orderId` with each requests.
>
> In these cases, the `ntakOrderId` is always the last provided `orderId`.

> - [NTAKOrderType](#ntakordertype)
> - [NTAKOrderItem](#create-an-order-item-instance)
> - [NTAKPayment](#create-a-payment-instance)

### Item Level Discounts

Besides the order level `discount`, every `NTAKOrderItem` can carry its own `discount` rate.

``` php
$order = new NTAKOrder(
    // ...
    orderItems: [
        // 20% off this one, regardless of the order level discount
        new NTAKOrderItem(..., discount: 20),
        // full price, even though the order is discounted by 10%
        new NTAKOrderItem(..., discount: 0),
        // no item level discount -> the order's 10% applies
        new NTAKOrderItem(...),
    ],
    discount: 10
);
```

The rules:

- The item level `discount` **overrides** the order level one, the two do **not** stack.
- `discount: null` (the default) means the item inherits the order level rate.
- An explicit `discount: 0` means full price, even when the order is discounted.
- The item level `discount` may have decimals (`discount: 22.48`, e.g. to sell an item for an exact price), the order level one is a whole number.
- Item discounts alone are enough to produce `KEDVEZMENY` line items, the order level `discount` may stay `0`.
- Discounts are still grouped by VAT and rounded per VAT group, as before. Each item's discount is computed as the delta of its rounded original and its rounded discounted sum, so the built order items always add up to the amount the guest pays.
- DRS deposits follow the discount of the item they belong to. An item with `isDrs: true` and `discount: 50` gets both its base price and its deposit discounted by 50%, the deposit half landing in the `E_0` VAT group.
- Service fee is calculated from the total that already has every item's own discount applied (items with `bypassServiceFee: true` still stay out of it).
- An item `discount` greater than `100` throws an `InvalidArgumentException`, just like the order level one.

### Messages (Requests)

#### Store, Update, Destroy Order (Rendelésösszesítő)

``` php
use Carbon\Carbon;
use Kiralyta\Ntak\Models\NTAKOrder;
use Kiralyta\Ntak\Models\NTAKPayment;
use Kiralyta\Ntak\NTAK;

$processId = NTAK::message($client, Carbon::now())
    ->handleOrder(new NTAKOrder(...));
```

> Returns the NTAK process ID string.
>
> - [NTAKOrder](#create-an-order-instance)

#### Close Day (Napzárás)

``` php
use Carbon\Carbon;
use Kiralyta\Ntak\Enums\NTAKDayType;
use Kiralyta\Ntak\NTAK;

$processId = NTAK::message($client, Carbon::now())
    ->closeDay(
        start:   Carbon::now()->addHours(-10), // Opening time (nullable)
        end:     Carbon::now(),                // Closing time (nullable)
        dayType: NTAKDayType::NORMAL_NAP,      // Day type
        tips:    1000                          // Tips (default 0)
    );
```

> Returns the NTAK process ID string.
>
> - [NTAKDayType](#ntakdaytype)

#### Verify (Ellenőrzés)

``` php
use Carbon\Carbon;
use Kiralyta\Ntak\Enums\NTAKDayType;
use Kiralyta\Ntak\NTAK;

$response = NTAK::message($client, Carbon::now())
    ->verify(
        processId: 'NTAK Process ID'
    );
```

> Returns an ```NTAKVerifyResponse``` instance

``` php
$response->successful();         // Check whether our message was processed successfully
$response->unsuccessful();       // Check whether our message was processed unsuccessfully
$response->status;               // Returns an NTAKVerifyStatus
$response->successfulMessages;   // Returns an array of the successful messages
$response->unsuccessfulMessages; // Returns an array of the unsuccessful messages
$response->headerErrors;         // Returns an array of the header errors
```

> If you encounter an unsuccessful message, you should further examine [NTAKVerifyStatus](#ntakverifystatus).
> It's recommended to wait at least 60 seconds before the first verification attempt of a processs ID.
> You can verify multiple order with verifyALl(array of process ids) - which returning an array of ```NTAKVerifyResponse``` instance

## Enums

Namespace of the enums:

``` php
namespace Kiralyta\Ntak\Enums;
```

You can use the ```values()``` static method on any of the enums, in order to get the available values.

### NTAKAmount

| name      | value ***string*** |
| --------  | ---------          |
| DARAB     | darab              |
| LITER     | liter              |
| KILOGRAMM | kilogramm          |
| EGYSEG    | egyseg             |

### NTAKCategory

| name                      | value ***string***                       |
| --------                  | -----------------                        |
| ETEL                      | Étel                                     |
| ALKMENTESITAL_HELYBEN     | Helyben készített alkoholmentes ital     |
| ALKMENTESITAL_NEM_HELYBEN | Nem helyben készített alkoholmentes ital |
| ALKOHOLOSITAL             | Alkoholos Ital                           |
| EGYEB                     | Egyéb                                    |

### NTAKSubcategory

| name                      | value ***string***                              |
| --------                  | ---------                                       |
| REGGELI                   | reggeli                                         |
| SZENDVICS                 | szendvics                                       |
| ELOETEL                   | előétel                                         |
| LEVES                     | leves                                           |
| FOETEL                    | főétel                                          |
| KORET                     | köret                                           |
| SAVANYUSAG_SALATA         | savanyúság/saláta                               |
| KOSTOLO                   | kóstolóétel, kóstolófalat                       |
| PEKSUTEMENY               | péksütemény, pékáru                             |
| DESSZERT                  | desszert                                        |
| SNACK                     | snack                                           |
| FOETEL_KORETTEL           | főétel körettel                                 |
| ETELCSOMAG                | ételcsomag                                      |
| EGYEB                     | egyéb                                           |
| VIZ                       | víz                                             |
| LIMONADE_SZORP_FACSART    | limonádé / szörp / frissen facsart ital         |
| ALKOHOLMENTES_KOKTEL      | alkoholmentes koktél, alkoholmentes kevert ital |
| TEA_FORROCSOKOLADE        | tea, forrócsoki és egyéb tejalapú italok        |
| ITALCSOMAG                | italcsomag                                      |
| KAVE                      | kávé                                            |
| ROSTOS_UDITO              | rostos üdítő                                    |
| SZENSAVAS_UDITO           | szénsavas üdítő                                 |
| SZENSAVMENTES_UDITO       | szénsavmentes üdítő                             |
| KOKTEL                    | koktél, kevert ital                             |
| LIKOR                     | likőr                                           |
| PARLAT                    | párlat                                          |
| SOR                       | sör                                             |
| BOR                       | bor                                             |
| PEZSGO                    | pezsgő                                          |
| SZERVIZDIJ                | szervizdíj                                      |
| BORRAVALO                 | borravaló                                       |
| KISZALLITASI_DIJ          | kiszállítási díj                                |
| NEM_VENDEGLATAS           | nem vendéglátás                                 |
| KORNYEZETBARAT_CSOMAGOLAS | környezetbarát csomagolás                       |
| MUANYAG_CSOMAGOLAS        | műanyag csomagolás                              |
| KEDVEZMENY                | kedvezmény                                      |

### NTAKDayType

| name                 | value ***string***   |
| --------             | -----------------    |
| ADOTT_NAPON_ZARVA    | Adott napon zárva    |
| FORGALOM_NELKULI_NAP | Forgalom nélküli nap |
| NORMAL_NAP           | Normál nap           |

### NTAKOrderType

| name       | value ***string*** |
| --------   | -----------------  |
| NORMAL     | Normál             |
| SZTORNO    | Storno             |
| HELYESBITO | Helyesbítő         |

### NTAKPaymentType

| name        | value ***string*** |
| --------    | -----------------  |
| KESZPENZHUF | Készpénz huf       |
| KESZPENZEUR | Készpénz eur       |
| SZEPKARTYA  | Szépkártya         |
| BANKKARTYA  | Bankkártya         |
| ATUTALAS    | Átutalás           |
| EGYEB       | Egyéb              |
| VOUCHER     | Voucher            |
| SZOBAHITEL  | Szobahitel         |
| KEREKITES   | Kerekítés          |

### NTAKVat

| name  | value ***string*** |
| ----- | -----------------  |
| A_5   | 5%                 |
| B_18  | 18%                |
| C_27  | 27%                |
| D_AJT | Ajt                |
| E_0   | 0%                 |

### NTAKVerifyStatus

| name             | value ***string*** |
| --------         | ---------          |
| BEFOGADVA        | BEFOGADVA          |
| TELJESEN_HIBAS   | TELJESEN_HIBAS     |
| RESZBEN_SIKERES  | RESZBEN_SIKERES    |
| TELJESEN_SIKERES | TELJESEN_SIKERES   |
| UJRA_KULDENDO    | UJRA_KULDENDO      |

## Contribution

``` bash
git clone git@github.com:kiralyta/ntak-php.git
cd ntak-php
composer install --dev
```

### Run Tests

Put your ```cer.cer``` and ```pem.pem``` files in ```./auth``` directory, then run:

``` bash
vendor/bin/phpunit src/Tests
```

## Last Words

I am not taking any responsiblities for the use of this package.

This is simply a personal project that could help other fellow software artisans to make requests to MTÜ.

It's still recommended to read the documentation of the RMS Interface, even in case of using this package.

Please feel free to open an issue if you encounter one.
