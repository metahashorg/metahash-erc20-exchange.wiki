# Welcome to the metahash-erc20-exchange wiki!

These wiki pages will get you familiar with functions, working principles and other features of converter that converts MHC to ERC20 and back.

## Kinds of conversion
metahash-erc20-exchange converter is technically called as `meta_erc_convert` and allows to convert the following currencies: 

1. MHC to ERC20. 
This means transferring from MHC wallet to ETH wallet. As a result, ETH wallet will be replenished with ERC20 tokens. This is the transaction from user's MHC wallet to the system’s general MHC, ETH wallet is specified as a parameter in the `data` field. 

2. ERC20 to MHC.
Back conversion means that there will be two transactions performed: 
* from MHC wallet to the general MHC wallet, ETH with ERC20 must be specified in the `data` field. 
* from ETH wallet to the system’s general ETH wallet (ERC20 tokens are transferred)

To find out more about converter working principles please see wiki page [How conversion runs](https://github.com/metahashorg/metahash-erc20-exchange/wiki/How-conversion-runs).

## Build and Run 
You can see C++ converter source code, find source codes by following this link [https://github.com/metahashorg/metahash-erc20-exchange/tree/master/src](https://github.com/metahashorg/metahash-erc20-exchange/tree/master/src) 

Having cloned the repository you can build and run meta_erc_convert converter, see [Build-and-Run](https://github.com/metahashorg/metahash-erc20-exchange/wiki/Build-and-Run) section.

