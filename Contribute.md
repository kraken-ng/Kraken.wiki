Kraken has a <b><ins>modular and scalable design</ins></b> that allows to extend and customize its usage. This design has been chosen because the post-exploitation process depends on the needs and objectives.

This section explains how to contribute to each of Kraken's components.

## Creating your own modules

Kraken modules are organized according to a **hierarchy** ("file-level") and a **specific layout** ("content-level"). The reason for maintaining this structure is to allow Kraken to be scalable and extensible, since anyone can develop one or more modules and integrate them easily.

To show an example of module-level contribution, the <b><ins>"mv"</ins></b> module will be used as an example and we will show the creation and structuring process.

### Preparation of the Module

Before we start, we must be aware of the following points about the new module that we are going to incorporate:

1. The purpose of the module (whether it re-implements a system command or is an abstract functionality).
2. The operating systems and technologies on which it can work.
3. The versions of the technologies for which it is available.
4. The arguments required by the module
5. Possible examples of use and error situations
6. If you need any specific functionality on the client side (dispatcher)
7. If you need a specific output format (formater)
8. If you have any external reference

These points will be essential when developing our module, because it is all the information that must be provided when registering and integrating it with Kraken. Once we have defined these points, we can move on to the creation of the module.

For this example, the process will be divided into the three supported technologies, since the module will be created for all of them:

### PHP module creation

We begin with the creation of the module in PHP language. The first step is to use the [PHP template](https://github.com/kraken-ng/modules/blob/main/template.php) that Kraken provides as a base. 

#### PHP Template Structure

Before editing, the general structure of the template will be explained. We start from the following code:

```php
#<?php


class Module_template
{
    private $SUCC_CODE        = 0;
    private $ERR_CODE         = 1;

    private $FIELD_SEPARATOR  = ",";
    private $VALUE_SEPARATOR  = "=";

    private $RESPONSE_STATUS  = "status";
    private $RESPONSE_MESSAGE = "message";

    private $return_code;

    public function __construct($cwd)
    {
        $this->return_code = $this->SUCC_CODE;
        $cwd = $this->normalizePath($cwd);
        chdir($cwd);
    }

    private function normalizePath($currPath)
    {
        $currPath = str_replace("\"", "", $currPath);
        $currPath = str_replace("'", "", $currPath);
        $currPath = str_replace("\\", "/", $currPath);
        return $currPath;
    }

    private function parseArgs($args)
    {
        preg_match_all('/"[^"]+"|\'[^\']+\'|\S+/', $args, $matches);
        return $matches[0];
    }

    private function generateResponse($result)
    {
        $response  = "";
        $response .= $this->RESPONSE_STATUS . $this->VALUE_SEPARATOR . $this->return_code;
        $response .= $this->FIELD_SEPARATOR;
        $response .= $this->RESPONSE_MESSAGE . $this->VALUE_SEPARATOR . bin2hex($result);
        return bin2hex($response);
    }

    private function doAction($param_one, $param_two, $param_three)
    {
        $result = "";

        try
        {
            $result = "do something";
        }
        catch (Exception $e)
        {
            $result .= $e->getMessage() . PHP_EOL;
            $this->return_code = $this->ERR_CODE;
        }

        return $result;
    }

    public function execute($args)
    {
        $result = "";

        $parsed_args = $this->parseArgs(hex2bin($args));

        if (sizeof($parsed_args) == 0)
        {
            $result = "Invalid arguments provided";
            $this->return_code = $this->ERR_CODE;
        }
        else
        {
            $result .= $this->doAction($parsed_args[0], $parsed_args[1], $parsed_args[2]);
        }
        return $this->generateResponse($result);
    }
}


$cwd = '#{CWD}';
$args = '#{ARGS}';
$module = new Module_template($cwd);
print($module->execute($args));
```

The base PHP module is a **Class**, which is instantiated and invoked. The class must follow a **name pattern** with the format: `Module_<name-of-module>`. Before its instance, we can see 2 variables:

- **cwd**: contains the path from where the module should be invoked (current working directory). Example: `/var/www/html`.
- **args**: contains a representation of the arguments to be passed to the module in HexString format. Example: `2f746d702f66696c655f61202f746d702f66696c655f62`.

The content of these variables is replaced by the agent before the module execution. Because, both the cwd and the module arguments, are dynamic data which the agent does not have until the moment in which the module is executed.

The class is instantiated by passing the **cwd** to the constructor: the first thing that is performed is to move to the target directory (this path contained in the cwd is sanitized to avoid spaces or invalid values sent by the client).

After this step, the `execute()` method is invoked passing the module arguments by parameter. This method is the responsible for processing the module arguments, treating them as required, invoking the `do...` and returning a response for the agent. Let's explain the flow of this method:

1. The HexString of the arguments is processed by calling `parseArgs()` and we obtain an array with the different arguments (this processing is performed based on a regular expression).
2. Then the necessary checks on the arguments are performed. In the case of the default template, it simply ensures the existence of arguments passed to the module.
3. After validation, the method that will be used to perform the actions that characterize the module is invoked. This method, by convention, should follow the name pattern: `do<Action>` (where 'Action' is the name of the action performed by the module. An example of a name will be shown later).
4. The `do...` method receives the arguments and performs the expected functionality. From this method you can create as many methods as you want to achieve its purpose. It is recommended to add an exception control to avoid unexpected situations.
5. Finally, with the value returned by the "do..." we proceed to encapsulate it in a special response format, which the agent is able to "process". Basically the structure of the response is something like: `HEXSTR(status=<RETURN_CODE>,message=HEXSTR(<OUTPUT>))`. The module prints this response because the agent captures it using the [output buffering](https://www.php.net/manual/es/function.ob-start.php) functions.

And here is the general structure of the PHP module template.

#### PHP Module Development

Next we are going to edit this template to convert it into the PHP `mv` module.

First, we have to change the Class name and the "do..." method to match the naming format. The modification looks like the following:

```php
#<?php


class Module_mv
{
    private $SUCC_CODE        = 0;
    private $ERR_CODE         = 1;

    private $FIELD_SEPARATOR  = ",";
    private $VALUE_SEPARATOR  = "=";

    private $RESPONSE_STATUS  = "status";
    private $RESPONSE_MESSAGE = "message";

    private $return_code;

    public function __construct($cwd)
    {
        $this->return_code = $this->SUCC_CODE;
        $cwd = $this->normalizePath($cwd);
        chdir($cwd);
    }

    private function normalizePath($currPath)
    {
        $currPath = str_replace("\"", "", $currPath);
        $currPath = str_replace("'", "", $currPath);
        $currPath = str_replace("\\", "/", $currPath);
        return $currPath;
    }

    private function parseArgs($args)
    {
        preg_match_all('/"[^"]+"|\'[^\']+\'|\S+/', $args, $matches);
        return $matches[0];
    }

    private function generateResponse($result)
    {
        $response  = "";
        $response .= $this->RESPONSE_STATUS . $this->VALUE_SEPARATOR . $this->return_code;
        $response .= $this->FIELD_SEPARATOR;
        $response .= $this->RESPONSE_MESSAGE . $this->VALUE_SEPARATOR . bin2hex($result);
        return bin2hex($response);
    }

    private function doMove($param_one, $param_two, $param_three)
    {
        $result = "";

        try
        {
            $result = "do something";
        }
        catch (Exception $e)
        {
            $result .= $e->getMessage() . PHP_EOL;
            $this->return_code = $this->ERR_CODE;
        }

        return $result;
    }

    public function execute($args)
    {
        $result = "";

        $parsed_args = $this->parseArgs(hex2bin($args));

        if (sizeof($parsed_args) == 0)
        {
            $result = "Invalid arguments provided";
            $this->return_code = $this->ERR_CODE;
        }
        else
        {
            $result .= $this->doMove($parsed_args[0], $parsed_args[1], $parsed_args[2]);
        }
        return $this->generateResponse($result);
    }
}


$cwd = '#{CWD}';
$args = '#{ARGS}';
$module = new Module_mv($cwd);
print($module->execute($args));
```

After this, I proceed to modify the `execute()` method to adjust the processing and validation of arguments to the case more similar to the unix command **mv**. It will be as follows:

```php
#<?php


class Module_mv
{
    private $SUCC_CODE        = 0;
    private $ERR_CODE         = 1;

    private $FIELD_SEPARATOR  = ",";
    private $VALUE_SEPARATOR  = "=";

    private $RESPONSE_STATUS  = "status";
    private $RESPONSE_MESSAGE = "message";

    private $return_code;

    public function __construct($cwd)
    {
        $this->return_code = $this->SUCC_CODE;
        $cwd = $this->normalizePath($cwd);
        chdir($cwd);
    }

    private function normalizePath($currPath)
    {
        $currPath = str_replace("\"", "", $currPath);
        $currPath = str_replace("'", "", $currPath);
        $currPath = str_replace("\\", "/", $currPath);
        return $currPath;
    }

    private function parseArgs($args)
    {
        preg_match_all('/"[^"]+"|\'[^\']+\'|\S+/', $args, $matches);
        return $matches[0];
    }

    private function generateResponse($result)
    {
        $response  = "";
        $response .= $this->RESPONSE_STATUS . $this->VALUE_SEPARATOR . $this->return_code;
        $response .= $this->FIELD_SEPARATOR;
        $response .= $this->RESPONSE_MESSAGE . $this->VALUE_SEPARATOR . bin2hex($result);
        return bin2hex($response);
    }

    private function doMove($sources, $dest)
    {
        $result = "";

        try
        {
            $result = "do something";
        }
        catch (Exception $e)
        {
            $result .= $e->getMessage() . PHP_EOL;
            $this->return_code = $this->ERR_CODE;
        }

        return $result;
    }

    public function execute($args)
    {
        $result = "";

        $parsed_args = $this->parseArgs(hex2bin($args));

        if (sizeof($parsed_args) < 2)
        {
            $result = "Invalid arguments provided. Specify a source file or directory to be moved to a destination";
            $this->return_code = $this->ERR_CODE;
        }
        else
        {
            $sources = array_slice($parsed_args, 0, -1);
            $dest    = end($parsed_args);
            $result .= $this->doMove($sources, $dest);
        }
        return $this->generateResponse($result);
    }
}


$cwd = '#{CWD}';
$args = '#{ARGS}';
$module = new Module_mv($cwd);
print($module->execute($args));
```

Finally, in the `doMove()` method, I put all the logic of my module: checks, functionality, error control, etc. With these changes, the module is completed:

```php
#<?php


class Module_mv
{
    private $SUCC_CODE        = 0;
    private $ERR_CODE         = 1;

    private $FIELD_SEPARATOR  = ",";
    private $VALUE_SEPARATOR  = "=";

    private $RESPONSE_STATUS  = "status";
    private $RESPONSE_MESSAGE = "message";

    private $return_code;

    public function __construct($cwd)
    {
        $this->return_code = $this->SUCC_CODE;
        $cwd = $this->normalizePath($cwd);
        chdir($cwd);
    }

    private function normalizePath($currPath)
    {
        $currPath = str_replace("\"", "", $currPath);
        $currPath = str_replace("'", "", $currPath);
        $currPath = str_replace("\\", "/", $currPath);
        return $currPath;
    }

    private function parseArgs($args)
    {
        preg_match_all('/"[^"]+"|\'[^\']+\'|\S+/', $args, $matches);
        return $matches[0];
    }

    private function generateResponse($result)
    {
        $response  = "";
        $response .= $this->RESPONSE_STATUS . $this->VALUE_SEPARATOR . $this->return_code;
        $response .= $this->FIELD_SEPARATOR;
        $response .= $this->RESPONSE_MESSAGE . $this->VALUE_SEPARATOR . bin2hex($result);
        return bin2hex($response);
    }

    private function doMove($sources, $dest)
    {
        $result = "";

        try
        {
            $dest = $this->normalizePath($dest);

            if ((sizeof($sources) > 1) && (@is_dir($dest) === false))
            {
                throw new Exception("mv: target '$dest' is not a directory", 1);
            }

            foreach ($sources as $source)
            {
                $source = $this->normalizePath($source);
                if (@file_exists($source) === false)
                {
                    $result .= "mv: cannot stat '$source': No such file or directory" . PHP_EOL;
                    continue;
                }

                if ((@file_exists($dest) === true) && (@is_dir($dest) === true))
                {
                    $dest_expand = $dest . DIRECTORY_SEPARATOR . basename($source);
                    if (@rename($source, $dest_expand) === false)
                    {
                        $result .= "mv: cannot move '$source' to '$dest_expand': Failed" . PHP_EOL;
                        continue;
                    }
                }
                else
                {
                    if (@rename($source, $dest) === false)
                    {
                        $result .= "mv: cannot move '$source' to '$dest': Failed" . PHP_EOL;
                        continue;
                    }
                }
            }
        }
        catch (Exception $e)
        {
            $result .= $e->getMessage() . PHP_EOL;
            $this->return_code = $this->ERR_CODE;
        }

        return $result;
    }

    public function execute($args)
    {
        $result = "";

        $parsed_args = $this->parseArgs(hex2bin($args));

        if (sizeof($parsed_args) < 2)
        {
            $result = "Invalid arguments provided. Specify a source file or directory to be moved to a destination" . PHP_EOL;
            $this->return_code = $this->ERR_CODE;
        }
        else
        {
            $sources = array_slice($parsed_args, 0, -1);
            $dest    = end($parsed_args);
            $result .= $this->doMove($sources, $dest);
        }
        return $this->generateResponse($result);
    }
}


$cwd = '#{CWD}';
$args = '#{ARGS}';
$module = new Module_mv($cwd);
print($module->execute($args));
```

#### PHP Module Versioning

After completing the development of the module, it should be placed on disk from the following steps:

1. We situate in the root directory of the modules: `modules/` (where the templates are located).
2. We create a directory with the name of our module: `mv`.
3. Inside the directory we just created, we save our module following the specific format (`<name>.<lang><version>.<lang>`). For this case: `mv.php8.php` (we define the module for the highest PHP version that we have tested its operation: 8).

Optionally, you can validate the operation of the module in different versions of the technology using the utility: [check_syntax](https://github.com/kraken-ng/utils/tree/main/check_syntax). This will allow us to detect possible errors and/or unexpected operation.

First we create the symbolic links for each version of the technology pointing to the `mv.php8.php` file.

```shell
ln -s mv.php8.php mv.php7.php
ln -s mv.php8.php mv.php5.6.php
ln -s mv.php8.php mv.php5.5.php
ln -s mv.php8.php mv.php5.4.php
```

Then we move to the utility directory and run the checker:

```shell
cd ../../utils/check_syntax/
# Remember to run the 'pull_php.sh' script to download the containers for each PHP version
python check_php.py
```

In the results, we can see that the `mv` module works for all PHP versions covered by Kraken:

```shell
[+] Module: 'mv.php5.6.php' for version '5.6' compiled successfully
[+] Module: 'mv.php5.6.php' for version '5.6' executed successfully
[+] Module: 'mv.php5.4.php' for version '5.4' compiled successfully
[+] Module: 'mv.php5.4.php' for version '5.4' executed successfully
[+] Module: 'mv.php5.5.php' for version '5.5' compiled successfully
[+] Module: 'mv.php5.5.php' for version '5.5' executed successfully
[+] Module: 'mv.php8.php' for version '8.0' compiled successfully
[+] Module: 'mv.php8.php' for version '8.0' executed successfully
[+] Module: 'mv.php8.php' for version '8.1' compiled successfully
[+] Module: 'mv.php8.php' for version '8.1' executed successfully
[+] Module: 'mv.php8.php' for version '8.2' compiled successfully
[+] Module: 'mv.php8.php' for version '8.2' executed successfully
[+] Module: 'mv.php7.php' for version '7.0' compiled successfully
[+] Module: 'mv.php7.php' for version '7.0' executed successfully
[+] Module: 'mv.php7.php' for version '7.1' compiled successfully
[+] Module: 'mv.php7.php' for version '7.1' executed successfully
[+] Module: 'mv.php7.php' for version '7.2' compiled successfully
[+] Module: 'mv.php7.php' for version '7.2' executed successfully
[+] Module: 'mv.php7.php' for version '7.3' compiled successfully
[+] Module: 'mv.php7.php' for version '7.3' executed successfully
[+] Module: 'mv.php7.php' for version '7.4' compiled successfully
[+] Module: 'mv.php7.php' for version '7.4' executed successfully
```

Performing this check is interesting because, if we had used a function that did not exist in an old version of PHP, this script would show us the error and we could correct it. Otherwise, we could drag an unknown bug and it would occur only in a specific environment (without giving us enough visibility to be able to identify and correct it).

#### PHP Module Registration

The next step is to register the module in the configuration file: [modules.py](https://github.com/kraken-ng/modules/blob/main/modules.py). In this file we define the characteristics of our module (the ones we have discussed in the "module preparation" section). You can take as a template the structure of any existing module that most closely approximates yours. However, each field of the structure is explained below:

- **Name**: this field contains the name of the module, which will be displayed in the Kraken console and help.
- **Description**: a short description about the module functionality.
- **Author**: the names of the module authors (one or multiple).
- **Template**: name of the template in the module directory (must match with the name of module).
- **Examples**: a list of examples of usage (the idea is to cover different cases).
- **Operating System**: operating systems supported by the module.
- **References**: references to external libraries of the module (only for .NET).
- **Arguments**: list of arguments in argparser format.
- **Dispatcher**: name of the component that will manage the execution and operation of the module (default: 'default').
- **Formater**: name of the component that will format the module output (default: 'default').

In the case of the "mv" module, the configuration structure, in Python dictionary format, would look like this:

```python
{
    "name" : "mv",
    "description" : "Move file/s or directory/ies to another destination",
    "author" : "@secu_x11",
    "template" : "mv",
    "examples" : [
        "mv example.txt demo.txt",
        "mv example.txt /tmp/example.txt",
        "mv example.txt /tmp",
        "mv example.txt /tmp/",
        "mv somedir otherdir",
        "mv somedir /tmp/somedir",
        "mv somedir /tmp",
        "mv somedir /tmp/",
        "mv example.txt demo.txt /tmp",
        "mv example.txt somedir /tmp"
    ],
    "so" : [
        {
            "name" : "Linux",
            "agents" : ["php"]
        },
        {
            "name" : "Windows",
            "agents" : ["php"]
        }
    ],
    "references" : [],
    "args": [
        {
            "sources": {
                "help": "Source files or directories",
                "nargs" : "*",
                "type":  str
            },
            "dest": {
                "help": "Destination file or directory",
                "nargs": 1,
                "type":  str
            }
        }
    ],
    "dispatcher" : "default",
    "formater" : "default"
}
```

Then, the module configuration dictionary is added to the `MODULE_COMMANDS` array. And with this, when relaunching Kraken, it will detect the new module and, if it fits the environment conditions, Kraken will load it to be able to use it:

```
(kraken) secu@x11 ~/Kraken (main)$ python kraken.py -c -m st -p utils/req2profile/examples/profile_testing_php_linux_st.json -k raw
(ST) www-data@b208172e9c50:/var/www/html$ help mv
usage: mv [sources [sources ...]] dest

Move file/s or directory/ies to another destination

positional arguments:
  sources  Source files or directories
  dest     Destination file or directory

Examples:
  mv example.txt demo.txt
  mv example.txt /tmp/example.txt
  mv example.txt /tmp
  mv example.txt /tmp/
  mv somedir otherdir
  mv somedir /tmp/somedir
  mv somedir /tmp
  mv somedir /tmp/
  mv example.txt demo.txt /tmp
  mv example.txt somedir /tmp

(ST) www-data@b208172e9c50:/var/www/html$ ls test.php

  -rw-r--r--  1      www-data  www-data  18     2023/03/08 11:06:14  test.php

(ST) www-data@b208172e9c50:/var/www/html$ mv test.php /tmp

(ST) www-data@b208172e9c50:/var/www/html$ ls /tmp/test.php

  -rw-r--r--  1      www-data  www-data  18     2023/03/08 11:06:14  test.php

(ST) www-data@b208172e9c50:/var/www/html$
```
