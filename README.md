# Driver Face ID — MyGeotab page (GPSFMS)

Static page for the Driver Face ID review screen, loaded inside MyGeotab as an add-in page
(`geotab.addin.driverFaceId`). It contains **code only** — no data, credentials or images.

All data is read and written through the Geotab API using the signed-in MyGeotab user's own
session, so Geotab's data access and security clearances apply. Opened outside MyGeotab, the
page shows nothing.

Add-in menu item (example):

```json
{ "url": "https://<owner>.github.io/<repo>/driverFaceId.html",
  "path": "GpsfmsVisionTrackMenu/",
  "menuName": { "en": "Driver Face ID" } }
```

The capture/matching pipeline is a separate private service and is not part of this repo.
