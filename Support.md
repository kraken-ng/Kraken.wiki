Kraken maintains exhaustive control of the technologies and versions for which the modules and agents are supported.

The <b><ins>retrocompatibility</ins></b> is essential if you (really) care about the correct functioning of the tool. In my opinion, it is a point of differentiation from other tools. 

## Clients

Kraken's client (the component that runs on the attacker's machine) is developed entirely in Python. It requires:
- **Python3.8 or higher**
- Python libraries from **requirements.txt**

> Note: I recommend using Conda/Miniconda to avoid problems with different versions of Python libraries (if installed) and to isolate the Kraken environment from other tools.

Although not mandatory, there are several components that require Docker to be installed in order to function properly. These components may or may not be used depending on the needs of the operator. The components that require Docker are listed below:
- Compiler: **container**
- Syntax checking utilities ([check_syntax](https://github.com/kraken-ng/utils/tree/main/check_syntax))
- Deployment environments for testing ([envs](https://github.com/kraken-ng/envs))

> Note: It's important to check the scenario in which it will work to avoid unexpected errors or missing dependencies.

## Agents

The different support versions of the available Kraken **executors** are listed in the following tables:

| Version | Eval | Create Function | Include | Require |
|:-------:|:----:|:---------------:|:-------:|:-------:|
| PHP 5.4 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 5.5 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 5.6 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 7.0 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 7.1 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 7.2 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 7.3 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 7.4 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 8.0 | :heavy_check_mark: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 8.1 | :heavy_check_mark: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: |
| PHP 8.2 | :heavy_check_mark: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: |

| Version | ClassLoader |
|:-------:|:-----------:|
| Java 6 | :heavy_check_mark: |
| Java 7 | :heavy_check_mark: |
| Java 8 | :heavy_check_mark: |
| Java 9 | :heavy_check_mark: |
| Java 10 | :heavy_check_mark: |
| Java 11 | :heavy_check_mark: |
| Java 12 | :heavy_check_mark: |
| Java 13 | :heavy_check_mark: |
| Java 14 | :heavy_check_mark: |
| Java 15 | :heavy_check_mark: |
| Java 16 | :heavy_check_mark: |
| Java 17 | :heavy_check_mark: |

| Version | CsharpCodeProvider | Assembly.Load | Emit MSIL |
|:-------:|:------------------:|:-------------:|:---------:|
| NET Framework 2.0 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |
| NET Framework 4.0 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |
| NET Framework 4.5 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |
| NET Framework 4.6 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |
| NET Framework 4.7 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |
| NET Framework 4.8 | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: |

## Modules

On the other hand, support in Kraken modules is not common, because depends on the combination of:

```
Module + Technology + Operating System
```

There is a summary table about the release status of Kraken modules:
- :heavy_check_mark: (done)
- :x: (not yet)
- :heavy_minus_sign: (not applicable in this context)

### Support on Linux

| Modules | PHP >=5.4 | PHP 7 | PHP 8 | JAVA 6 | JAVA >=7 |
|:-------:|:-----:|:-----:|:-----:|:------:|:------:|
| cat | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| cd | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| chmod | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| cp | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| download | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| execute | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| find | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| grep | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| id | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ls | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| mkdir | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| mv | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| netstat | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| ps | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| pspy | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| rm | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| sysinfo | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| tcpconnect | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| touch | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| upload | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| webinfo | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |

### Support on Windows

| Modules | PHP >=5.4 | PHP 7 | PHP 8 | JAVA 6 | JAVA >=7 | NET 2 | NET 3.5 | NET 4.0 |
|:-------:|:-----:|:-----:|:-----:|:------:|:------:|:-------:|:-------:|:-------:|
| amsi_patch | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| cat | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| cd | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| cp | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| download | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| driveinfo | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| dump_iis_secrets | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| dup_token | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| enum_antivirus | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| execute | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| execute_assembly | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| execute_with_token | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| find | :x: | :x: | :x: | :x: | :x: | :x: | :x: | :x: |
| grep | :x: | :x: | :x: | :x: | :x: | :x: | :x: | :x: |
| hotfixes | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| id | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| impersonate | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| list_tokens | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ls | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| mkdir | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| mv | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| netstat | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :x: | :x: | :x: |
| powerpick | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ps | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| pspy | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :x: | :x: | :x: |
| reg_dump_trans | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| rm | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| sc | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| set_token | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| show_integrity | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| sysinfo | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| tcpconnect | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| touch | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| upload | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| whoami | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

## Version testing

In order to check each version of each module, a utility called [check_syntax](https://github.com/kraken-ng/utils/tree/main/check_syntax) has been developed. This tool automates the compilation and execution of each module for all supported versions of each technology (in some cases this orchestration is done through the deployment of Docker containers).

On the other hand, a more thorough usability check has been performed using Kraken's [test environments](https://github.com/kraken-ng/envs). It is possible that, in some particular environment, some module does not work as expected, in that case, please open an issue to fix it!
