# Build and Run

1. Clone repository:  
```shell
git clone https://github.com/metahashorg/metahash-erc20-exchange 
```
2. Build `meta_erc_convert` binary file from source codes. Use executable file for build  [https://github.com/metahashorg/metahash-erc20-exchange/blob/master/build/build.sh](https://github.com/metahashorg/metahash-erc20-exchange/blob/master/build/build.sh) 
3. Copy converter config: meta_erc_convert.conf and add it to the binary file.
The content of the config file is as follows: 
```shell
meta_erc_convert:
{
   thread_count=2,  // number of threads
   port=1234, // service port
   host="127.0.0.1",  // host
   directory_db="./db/", // path to the directory containing database. Please not: Directory is obligatory! While the first start of the service there will be created subdirectories with the required data in this directory.
   common_eth="common_eth_address_for_transactions", // address of the general eth wallet
   common_mhc="common_mhc_address_for_transactions", // address of the general mhc wallet
   host_cr_eth="api.methash.io", // host of the service for sending requests about ETH wallets state
   host_cr_mhc="x.x.x.x", // host of the service for sending requests about MHC wallets state
   path_cr_eth="/", // path of the service for sending requests about ETH wallets state
   path_cr_mhc="/", // path of the service for sending requests about MHC wallets state
   port_cr_eth=1234, // port of the service for sending requests about ETH wallets state
   port_cr_mhc=1234, // port of the service for sending requests about MHC wallets state
   address_erc_tkn="address_erc_token", // address of ERC20 token for transfer
   group_eth="name_of_group_batch_eth", // name of the group for the batched tracking of address transactions
   common_pass_eth="password_to_common_eth_address" // password to the general ETH wallet for performing transactions
};
```
4. Run converter as binary file without params: 
```shell
./meta_erc_convert
```