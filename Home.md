# What is Amylian DeepClone

DeepClone is a package providing deep cloning (copying) of object instances in PHP.

Contrary to PHP's own clone functionality it does __not__ rely on the class implementing it's cloning in the magic function`__clone()`.

# Basic Usage

DeepClone can be configured to handle special cases (e.g. instances of classes to be excluded from cloning in the instance tree), but in most cases this is not necessary. The straight forward use of DeepClone is:

```php
$clonedObject = \Amylian\DeepClone\DeepClone::copy($originalObject);

