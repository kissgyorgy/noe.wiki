# Payments
For now we are going with SimplePay's online payment solutions without card registration with one-step payments (ie: authorization and capturing are tied together, we don't have to ask for both of them).

Email is a required field for each SimplePay transaction. We are not planning to take emails from our users, therefore we use a placeholder email address for all the transactions: `payments@rollet.hu` <<< This needs to be changed to a real email address.

# Billing
Billing means both receipts and VAT invoices. We use szamlazz.hu for billing.


# Requirements
We agreed with @yesokay on the followings:

* Minden seatnek van paymentje
* A transaction csak SimplePay Transactio
* Helyszíni fizetésnek nincs transactionje
* Egy Simplepay transaction több paymenthez is tartozhat
* A beutalós seatnek is van paymentje
* Helyszínen be kell írni a kártyatranzakció blokk számát, amit a paymenten note-ként tárolunk csak könyvelési okokból
* Paymenten tároljuk, hogy ki lett-e fizetve, vagy sem
* A beutaló is egy payment method type
* A beutaló számát is be kell írni helyszínen
* A transaction darabszám és összeg csak a SimpePayyel egyezik meg
* A Payment darabszám megegyezik a Seat darabszámmal
* Lehet kevesebb darab kész payment, mint Seat (pl, ha nem megy el az ember tesztelni)
* A kész payment összegek summája megegyszik a Simple + Minden más (helyszíni kártyás fizetések) summájával
* Vezessük be a Termék kódot (kódban, nem adatbázisban): Név, Ár, Payment Method (Simple/OnSite)
* Termék példák: Teszt Online (10000), Tesz onSite (12000), Beutaló (0), Fradi Kupon Online (5000), Vodafon Kupon OnSite (7500)

![image](uploads/e6f2c890d19f9ead000cd2ad80208dce/image.png)
