
## PHP wrappers

```
php://filter/convert.base64-encode/resource=/etc/passwd
```


> What the above code does?
> It allows you to encode the results of /etc/passwd which were not supposed to be accessible into base64 encoding.


```
data:text/plain, <?php%20phpinfo();%20?>
```

> Break down of the above code
> 1. data - php data wrapper stream
> 2. text/plain - MIME type to be executed
> 3. <?php%20phpinfo();%20?> - payload to be executed, here displays php config information 
> NOTE : %20 is a white space ' '

## Base Directory Breakouts

> Take a look at the following code

```php
function containsStr($str, $subStr){
    return strpos($str, $subStr) !== false;
}

if(isset($_GET['page'])){
    if(!containsStr($_GET['page'], '../..') && containsStr($_GET['page'], '/var/www/html')){
        include $_GET['page'];
    }else{ 
        echo 'You are not allowed to go outside /var/www/html/ directory!';
    }
}
```

> containsStr() checks if the second string exists in the first string and here it is used to check if the string '../..' which are typical file navigation strings exist in the query and if they are then the query is not allowed. secondly it also checks if it contains '/var/www/html/'
> **What can be done to still get the /etc/passwd?**
> Here you can use the payload '/var/www/html/ ..//..//..//etc//passwd'
> This works because // is consider the same as / and will not be considered a substring by the containsStr function

### What is Obfuscation?

These are basic security bypassing techniques that try to bypass security measures against LFI([Local file inclusion](LFI.md)) or RFI([Remote FIle Inclusion](RFI.md)). Most security measures do not allow traditional file traversing strings like '../' hence attackers use the following ways to traverse the file system on the server machine: 

> - ../ is mapped to its encoded web format ie '%(hex of the symbol)' hence ../ will become '%2e%2e%2f' and if the application decodes the input twice then it becomes %252e%252e252f'
> - Some other method employed by attackers could use the payload format '....//' to bypass standard string matching security mechanism.
> Note :
> '2e' = '.'
> '2f' = '/'


## PHP session files

PHP session files can also be used in an [[LFI]] attack, leading to [Remote Code Execution](RCE), particularly if an attacker can manipulate the session data. In a typical web application, session data is stored in files on the server. If an attacker can inject malicious code into these session files, and if the application includes these files through an [[LFI]] vulnerability, this can lead to code execution.

```php
if(isset($_GET['page'])){     
	$_SESSION['page'] = $_GET['page'];     
	echo "You're currently in" . $_GET["page"];     
	include($_GET['page']); 
}
```

An attacker can inject malicious code in session variable while exploiting the [LFI](LFI) vulnerability. This can be achieved by sending the payload 
`<?php%20echo%20phpinfo();%20?>`

![[1.png]]

This code is saved in the session file of the sever.Since session ids are hashed they are stored in the cookies.

![[2.png]]

Now by accessing the URL `?page=/var/lib/php/sessions/sess_[sessionID]` the attacker can executed the code that was sent to the session variable of the server.

