# Selecting Express changes the delivery fee but leaves the order total at $48.00

## Starting state

Open the checkout lab with one $48.00 field notes set and Standard delivery selected. Use fictional order data. Add your browser version and operating system when reproducing.

## Steps to reproduce

1. Confirm that Standard shows a $0.00 delivery fee and a $48.00 order total.
2. Select Express ($8.00).
3. Read the Delivery and Order total rows.

## Expected result

The order total increases to $56.00 ($48.00 + $8.00).

## Actual result

The Delivery row updates to $8.00. The Order total still reads $48.00.

## Evidence

![Express shipping is selected. The delivery fee is $8.00, but the order total is still $48.00.](express-order.jpg)

The selected option and both amounts are visible together. A second tester can check the reported behavior from this attachment before reproducing it.

## Scope

Switch back to Standard to restore the $0.00 fee. Select Express again to reproduce the mismatch. This exercise has no payment step.
