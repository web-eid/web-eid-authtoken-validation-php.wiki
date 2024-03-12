To debug PHP tests in Ubuntu (assuming PHP 8.2 is the default) with Visual Studio Code:

1. Install Xdebug:

   ```sh
   sudo apt install php8.2-dev
   sudo pecl install xdebug
   ```

2. Enable Xdebug:

   ```sh
   php --ini # verify the INI file location
   sudo su
   echo 'zend_extension=/usr/lib/php/20220829/xdebug.so' >> /etc/php/8.2/cli/conf.d/99-xdebug.ini
   ```

3. Verify that it is enabled:

   ```sh
   $ php --version
   PHP 8.2.16 (cli) (built: Mar  7 2024 08:55:56) (NTS)
   Copyright (c) The PHP Group
   Zend Engine v4.2.16, Copyright (c) Zend Technologies
       with Zend OPcache v8.2.16, Copyright (c), by Zend Technologies
       with Xdebug v3.3.1, Copyright (c) 2002-2023, by Derick Rethans
   ```

4. Activate debugging by adding the following lines to `/etc/php/8.2/cli/conf.d/99-xdebug.ini`:

   ```
   xdebug.mode = debug
   xdebug.start_with_request = yes
   ```

5. Open VS Code and install the [PHP Debug extension](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug).

6. Activate debugging according to instructions on the extension site.

   1. _In your project, go to the debugger and hit the little gear icon and choose *PHP*. A new launch configuration will be created for you..._

7. Test debugging.

   1. Add a breakpoint in VS Code.
   1. Press the _Listen for Xdebug_ button in _Run and debug_ mode, the debugging session will become active.
   1. Run tests on command-line with `composer test`.
   1. The breakpoint will be hit in VS Code, you can examine the variables and use the debugging toolbar:  
![image](https://github.com/web-eid/web-eid-authtoken-validation-php/assets/44880/c6e291e5-02c7-445a-a1e7-27676e894ae6)
