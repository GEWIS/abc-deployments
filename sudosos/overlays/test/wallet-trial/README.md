# Test wallet trial

Merge this overlay after the SudoSOS wallet image workflow has published the tag in `wallet.yaml` and verified its registry digest. The test backend must include the recipient-only deposit receipt and wallet activity contracts from SudoSOS #279 and #304. Use the test Stripe configuration for the top-up rehearsal.

Visit [Try the wallet](https://sudosos.test.gewis.nl/wallet-trial) on a fresh browser, then press **Try the wallet**. The switch sets a host-only preference for 30 days. Member sign-in and API permissions still apply. The test wallet owns the home, activity, profile, login, reset, terms, and auth callback/QR pages for that browser. The existing dashboard handles the other pages.

Check sign-in through the registered GEWIS Web callback, open an activity receipt, and complete a test top-up through payment return and settlement. From the same browser, check the POS with and without its existing beta preference. Also try the classic dashboard from a fresh browser.

Open [Return to classic SudoSOS](https://sudosos.test.gewis.nl/wallet-trial/leave) to clear the wallet preference. This endpoint is served independently of the wallet image. A browser already enrolled in the older dashboard beta returns to its previous dashboard.

To end the trial for everyone, revert the test overlay change. For an immediate routing rollback that lets already-open tabs finish loading their assets, first disable the wallet page rule in `routes.yaml` and remove the join endpoint from the switch. Keep the asset route and leave endpoint until open sessions have drained.
