=== Paid Memberships Pro - VAT Tax Add On ===
Contributors: strangerstudios
Tags: paid memberships pro, pmpro, tax, vat, eu
Requires at least: 5.0
Tested up to: 7.2
Stable tag: 0.8.8

Calculate VAT tax at checkout and allow customers with a VAT Number to avoid the tax.

== Description ==

This plugin adds a new section on the Membership Checkout form titled "VAT Information". The customer can select their country of residence from a drop-down box, or check "I have a VAT number" and enter their VAT number to avoid the tax. The entered VAT number is validated using the SOAP service provided through the European Commission (http://ec.europa.eu/taxation_customs/vies/technicalInformation.html).

VAT rates are automatically calculated based on the constant rates defined in the plugin. The rates in our plugin are those currently listed by the European Commission (http://ec.europa.eu/taxation_customs/index_en.htm)

== Installation ==

1. Make sure you have the Paid Memberships Pro plugin installed and activated.
1. Upload the `pmpro-vat-tax` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the `Plugins` menu in WordPress.
1. Update your payment settings to make sure you are collecting billing address at checkout.
1. If you are using a gateway like PayPal Express that doesn't collect a billing address, install and activate the Add Address for Free Levels addon.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the GitHub issue tracker here: https://github.com/strangerstudios/pmpro-vat-tax/issues

For immediate help, also post to our premium support site at http://www.paidmembershipspro.com for more documentation and our support forums.

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at http://www.paidmembershipspro.com for more documentation and our support forums.

== Changelog ==
= 0.8.8 - 2026-12-09 =
* ENHANCEMENT: The VAT rate on orders and invoices is now shown as a localized percentage. #88 (@dparker1005)
* BUG FIX: The VAT number is now ignored at checkout unless "I have a VAT number" is checked, and ignored for buyers in the Seller Country. Buyers in these cases who were previously charged 0% will now be charged VAT. #86 (@dparker1005)
* BUG FIX: Fixed a fatal error at checkout when the PHP SOAP extension is not installed. VAT numbers can't be verified in that case. #87 (@dparker1005)
* BUG FIX: Fixed a typo in the VAT number verification messages. #89 (@dparker1005)

= 0.8.7 - 2026-11-18 =
* ENHANCEMENT: Updated VAT checkout and settings text to no longer refer only to the EU, since the United Kingdom is also supported. #84 (@dparker1005)
* BUG FIX: Fixed an issue where a VAT number from an abandoned or failed checkout could be applied to a later checkout. VAT checkout fields are no longer stored in the PHP session, so offsite gateways now require PMPro 2.12.3+ to restore them. #82 (@dparker1005)
* BUG FIX: The "I have a VAT number" checkbox and VAT Number field are now hidden and cleared when the billing country is the seller's country. #83 (@dparker1005)
* BUG FIX: Fixed the VAT notice being added to level costs on every page when no Checkout page is set. The notice now uses PMPro's checkout page detection. #85 (@dparker1005)

= 0.8.6 - 2026-09-28 =
* SECURITY: VAT numbers are now always verified on the server before the VAT exemption is applied at checkout. #80 (@dparker1005)
* SECURITY: The EU VAT seller country setting is now only saved on a nonce-verified Payment Settings save. #79 (@dparker1005)
* ENHANCEMENT: Improved sanitization and escaping to resolve Plugin Check security findings. #79 (@dparker1005)
* BUG FIX: Fixed a fatal error when the EU VAT number lookup service could not be reached. #80 (@dparker1005)

= 0.8.5 - 2026-03-12 =
* ENHANCEMENT: Improved the detection of recurring orders during `pmprovat_pmpro_added_order()`. #78 (@dparker1005)
* REFACTOR: Removed a deprecated call to the core `pmpro_doing_webhook()` function. #78 (@dparker1005)

= 0.8.4 - 2025-11-04 =
* BUG FIX: Corrected a compatibility issue preventing the seller country option from appearing in installations using PMPro version 3.5 and above. #77 (@dparker1005)

= 0.8.3 - 2025-10-30 =
* ENHANCEMENT: Updated VAT rates for Estonia and Romania as required. (@mircobabini)

= 0.8.2 - 2025-02-27 =
* BUG FIX: Fixed an issue where the checkbox was incorrectly placed on the checkout page for VAT numbers. (@ideadude)

= 0.8.1 - 2025-02-26 =
* ENHANCEMENT: Updated VAT rates for Finland and Slovakia as required. (@mircobabini)

= 0.8 - 2024-07-18 =
* ENHANCEMENT: Added support for v3.1+ Paid Memberships Pro frontend changes. #120 (@andrewlimaza, @kimcoleman)
* ENHANCEMENT: Added support for V3.1+ Paid Memberships Pro new order hook using the `pmpro_order_single_meta` action. (@kimcoleman)

= 0.7.3 - 2024-02-09 =
* ENHANCEMENT: Improved logic to validate VAT numbers for all countries. This will automatically strip the country code from the VAT number if entered in order to validate correctly. (@andrewlimaza)
* ENHANCEMENT: Improved logic around debugging VAT number validation. (@mircobabini)
* BUG FIX: Fixed an issue where the validation tag was not being removed when re-entering VAT number after a failed validation. (@mircobabini)

= 0.7.2 - 2023-08-01 =
* ENHANCEMENT: Moved filter `pmprovat_skip_validation` for better performance and logic reasons. (@mircobabini)
* ENHANCEMENT: Improved text domain and localization. (@JarrydLong)
* ENHANCEMENT: Improved accessibility by adjusting HTML heading tags to the correct size. (@michaelbeil)
* ENHANCEMENT: Using pmpro_is_checkout for improved reliability to figure out if we need to run code on the checkout page. (@dparker1005)
* BUG FIX: Improved compatibility for Greece customers and VAT numbers and fixes a fatal error when reacing the confirmation page. (@andrewlimaza)

= 0.7.1 - 2021-01-28 =
* ENHANCEMENT: Added additional validation for UK VAT numbers. (Thanks, nikifoth on GitHub)

= 0.7 - 2021-01-27 =
* ENHANCEMENT: UK VAT numbers are automatically validated as true. The EU API no longer supports UK VAT numbers. The UK VAT APIs are difficult for end users to integrate with.
* ENHANCEMENT: Added Sweedish translation files.
* ENHANCEMENT: Added the pmprovat_hide_vat_if_same_country filter. Enable through custom code.

= .6 - 2020-11-03
* ENHANCEMENT: Updated Romanian VAT to 19%. (Thanks, Mirco Babini)
* ENHANCEMENT: Added German language files. (Thanks, Maja Benke)
* ENHANCEMENT: Added pmprovat_skip_validation filter. If set to __return_true, the VAT verification API request will be skipped. This is useful if you do VAT verification manually later or have a high traffic site that would hit rate limits. (Thanks, Mirco Babini)
* BUG FIX/ENHANCEMENT: Fixed warnings and notices.
* BUG FIX/ENHANCEMENT: Now correctly calculating the tax amount and subtotal on recurring orders. Requires PMPro v2.5+.
* BUG FIX: No longer double applying tax on recurring orders, which was happening in some cases.

= .5.2 =
* ENHANCEMENT: Improved fields display on membership checkout page to use no tables for compatibility with Paid Memberships Pro v1.9.4.
* ENHANCEMENT: Added a pmprovat_calculated_taxes filter to modify TAX amount (in support of different VAT rates for different products, not charging VAT for certain products/levels, etc)

= .5.1 =
* BUG FIX: Incorrect function name resulted in Order export not working
* BUG FIX: If seller country feature was enabled, VAT number section was still shown.
* BUG FIX: Fixed incorrect CSS class when displaying verified text for VAT number verification.

= .5 =
* FEATURE: Added GEOIP support. Must install and activate the GeoIP Detect plugin.
* BUG: We didn't need to convert GB to UK when validating VAT numbers. The VAT service expects GB. That's the EU code.
* BUG/ENHANCEMENT: Updated the AJAX code to avoid issues on sites with PHP warnings/etc.

= .4.1 =
* BUG: The United Kingdom has the ISO country code GB but VAT uses UK. Similarly Greece has the ISO country code GR but VAT uses EL. We are still using the ISO code in the internal arrays of this addon so we can compare them to the ISO codes used in the billing country PMPro already captures. However, we are now swapping GB to UK and GR to EL when validating the VAT number and storing the "VAT Country" in order notes, on the invoices page, and in the order CSV export.

= .4 =
* BUG: Fixed bug where checkouts to non-EU countries with the EU Country value not set were failing. These checkouts should go through fine without VAT applied.
* BUG/ENHANCEMENT: Hiding VAT stuff from free levels and not requiring an EU country.
* ENHANCEMENT: Now saving the VAT Number, VAT Country, and VAT Tax Rate to the order notes.
* ENHANCEMENT: Also added VAT Number, VAT Country, and VAT Tax Rate to the orders export CSV.
* ENHANCEMENT: Also added VAT Number, VAT Country, and VAT Tax Rate to the invoice bullets.
* ENHANCEMENT: Added pmprovat_getTaxRate($country, $state = NULL) function to get tax rates out of our global array.
* ENHANCEMENT: Can choose a "Seller Country" from the payment settings page. In the future, we may disallow customers from the same member country as the vendor from using their VAT Number for exemption. However, we need to verify the legal details of that first. For now, the seller country is just stored in the DB as an option.
* ENHANCEMENT: Better wrapping of strings for localization.

= .3 =
* FEATURE: Now supports PayPal Express and TwoCheckout
* BUG: Fixed various issues with the hide/show logic for the VAT area at checkout.
* BUG: Fixed various issues with VAT Number validation
* BUG: Change UK to GB in the country list.
* BUG: If Greece was selected, it sent VAT prefix as "GR" while it should be "EL".
* ENHANCEMENT: Added Croatia (HR) to the country list.
* ENHANCEMENT: Ordered the country list by the country name.
* ENHANCEMENT: Up to date VAT rates.

= .2 =
* BUG: Fixed bug where VAT was not applied if only a country of residence was chosen vs having the billing country set.
* ENHANCEMENT: Now setting the country of residence to the billing address if the country of residence is blank when the billing address is changed.

= .1.1 =
* BUG: Fixed warnings and issues when $bcountry was not available.

= .1 =
* Original version.
