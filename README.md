# Loan EMI Schedule (Reducing Balance) in PHP

A small reference for generating an EMI amortisation schedule on a reducing-balance basis, the method used by most Indian banks and NBFCs for term loans.

## Formula

EMI = P x r x (1 + r)^n / ((1 + r)^n - 1)

- P = principal
- r = monthly interest rate (annual rate / 12 / 100)
- n = number of monthly instalments

## PHP example

```php
function emiSchedule(float $principal, float $annualRate, int $months): array
{
    $r = $annualRate / 12 / 100;
    $emi = $r > 0
        ? $principal * $r * pow(1 + $r, $months) / (pow(1 + $r, $months) - 1)
        : $principal / $months;
    $emi = round($emi, 2);

    $balance = $principal;
    $rows = [];
    for ($i = 1; $i <= $months; $i++) {
        $interest = round($balance * $r, 2);
        $principalPart = ($i === $months) ? $balance : round($emi - $interest, 2);
        $balance = round($balance - $principalPart, 2);
        $rows[] = [
            'month' => $i,
            'emi' => $i === $months ? round($principalPart + $interest, 2) : $emi,
            'interest' => $interest,
            'principal' => $principalPart,
            'balance' => max($balance, 0),
        ];
    }
    return $rows;
}
```

The last instalment absorbs rounding differences so the balance ends at exactly zero.

## Things real lending systems also need

- Broken-period interest when disbursement is mid-month
- Part-prepayment with a choice to reduce EMI or tenure
- Moratorium periods
- Penal interest on overdue instalments
- DPD and NPA classification from actual repayments

---

Written by Arun Tyagi, Laravel developer in Noida, India. I build loan management systems for NBFCs and lenders: [loan management system](https://aruntyagi.com/solutions/loan-management-system). Website: [aruntyagi.com](https://aruntyagi.com/)
