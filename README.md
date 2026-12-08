# Merchant risk for a wave of new sellers

*A showcase of a private project. The code isn't public; it's available for review under a trial agreement.*

## The problem

When Lemon Squeezy announced it was shutting down, hundreds of Indian SaaS sellers needed a new payment provider at the same time. For the provider taking them on, that's hundreds of onboarding reviews in a few months.

Checked one at a time, almost every application looks clean. Each seller sends the same basics: directors, PAN, bank account, website. The risky ones don't look risky on their own. **They look risky together:**

- three "different" companies paying out to the same bank account
- a new applicant with the same director as a merchant that was already removed
- two stores whose customers overlap almost completely

## The approach

- **Check every applicant against every other applicant**, and against the merchants the provider already has, including ones it removed.
- **Link merchants through the details they share**: directors, PANs, settlement accounts, phones, websites, and customers. Customers are matched through a keyed hash of their email, so the provider can see an overlap without ever seeing an address.
- **Raise one case per linked group**, not one alert per merchant, so a reviewer sees the whole pattern at once.
- **Read the seller's Lemon Squeezy history** for behaviour that doesn't fit what they say they sell.
- **Explain every flag in plain words**, such as "shares a settlement account with a merchant removed earlier", so the reviewer decides. Nothing is approved or rejected automatically.

## Results

On a synthetic wave of 150 sellers with 49 planted bad ones:

- **Caught 42 of the 49.**
- **Flagged 9 that looked like merchants already removed**, coming back under a new name.
- **Run on Lemon Squeezy history alone**, without any of the provider's own transaction data, it caught the same 42. It flagged 4 innocent sellers instead of 2.

The links that catch bad sellers mostly come from basic onboarding checks, not from years of payment history. So a new provider can screen a wave well from day one.

## Limits

- Tested on synthetic data only, never on real merchants.
- The planted bad sellers were designed by the same person who built the checks, so the numbers are a best case until it's tested on data it hasn't seen.

## Related public work

[ls-switch](https://github.com/bhavya-panipat/ls-switch): the tooling to move those sellers' subscribers without charging anyone twice. Its wave console reads this review's output.

Built by Bhavya Pandey.
