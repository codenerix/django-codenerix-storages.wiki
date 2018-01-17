Version 2.x from this package are not compatible with version 1.x, make sure you setup your requrements.txt with django-codenerix-storages<2 so it won't upgrade to version 2 without you doing the right migration.

Version 2.x is incompatible with version 1.x since:
* The full structure of the Storage system has been increased to be able to manage any size and distribution of a company's storage.
* Several new models for stock movements have been added.