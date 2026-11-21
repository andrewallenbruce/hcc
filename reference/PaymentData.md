# X12-820 Transaction Remittance Data

Represents one ST\*820 transaction, typically a capitation payment
remittance from a state Medicaid agency or CMS to a managed care plan.

## Usage

``` r
PaymentData(
  source = NA_character_,
  report_date = .Date(numeric(0L)),
  payment_date = .Date(numeric(0L)),
  total_amount = numeric(0),
  check_number = NA_character_,
  payee = Party(),
  payer = Party(),
  payments = list()
)
```

## Arguments

- source:

  `<chr>` `ISA-06` Interchange sender ID, e.g., "CALIFORNIA-DHCS"

- report_date:

  `<Date>` `GS-04` Transaction date (YYYY-MM-DD)

- payment_date:

  `<Date>` `BPR-16` EFT effective date (YYYY-MM-DD)

- total_amount:

  `<chr>` `BPR-02` Total payment amount

- check_number:

  `<chr>` `TRN-02` EFT/check trace number

- payee:

  `<hcc::Party>` Receiving organization name, street address, city,
  state, zip

- payer:

  `<hcc::Party>` Paying organization name, street address, city, state,
  zip

- payments:

  list of `<hcc::Payment>` objects, per-member payment records

## Value

A `<hcc::PaymentData>` S7 object

## Examples

``` r
if (FALSE) {
x = edi_parse(hcc::x12_EX$`820`$`218`$`820_Child_Health_Plus_Payment_EFT`)
}
```
