# Karyz

Karyz is a mobile credit ledger for small shops in Kyrgyzstan. At the counter, a shopkeeper needs both the amount a customer owes and the entries behind it.

| Event | Change | Outstanding balance |
| --- | ---: | ---: |
| Customer takes groceries on credit | +1,200 KGS | 1,200 KGS |
| Customer makes a partial payment | −450 KGS | 750 KGS |

<img src="images/karyz-account.png" alt="Example account showing 1,200 KGS in purchases, 450 KGS repaid, and 750 KGS outstanding" width="330">

*English-language preview of the React and Capacitor version using fictional transactions.*

## How the mobile ledger works

In the Expo implementation, SQLite stores customers and operations separately. Each operation references a customer and records an amount, a type, and a timestamp. The balance query adds credit purchases and subtracts repayments. A customer with no transactions starts at zero. An index on customer ID and creation time supports account history lookups.

A separate React and Capacitor version stores records locally and supports customer search, transaction history, and data import and export. The app interfaces support Kyrgyz and Russian.

[Back to the portfolio](https://github.com/emirlan-0)
