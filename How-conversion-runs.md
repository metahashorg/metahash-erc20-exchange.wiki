# How conversion runs

## Conversion from MHC to ERC20.

To convert MHC to ERC20 you need to have 2 addresses: MHC wallet from which MHC will be converted and ETH wallet where ERC20 tokens will be credited. 
To convert you need to transfer MHC from user’s MHC wallet to system’s general MHC wallet and specify user’s ETH wallet address in the `data` field. 

The converter running principle is as follows: the service tracks incoming transactions being transferred to the system’s general MHC wallet. If there is a new transaction that meets the requirements, the service proves that the token limit is not exceeded and after that transfers ERC20 tokens from general ETH wallet to the user’s ETH wallet that was specified while MHC transaction in the `data` field. If the transfer is completed successfully, the service writes transferred funds from user’s MHC wallet off. If ETH transfer was not completed for any reason, transaction is marked as incompleted. Service will attempt to complete transaction until it becomes completed successfully before the next looking for new transaction.   


## Conversion from ERC20 to MHC. 

To convert ERC20 to MHC you need to perform MHC transaction and specify in the `data` field address of the ETH wallet from which ERC20 tokens will be written off and transferred to MHC address specified in transaction. 

After performing this transaction you need to transfer desired amount of tokens from your ETH wallet to system’s general ETH wallet. 
The converter running principle is as follows: the service tracks incoming transactions being transferred to the general MHC address. If there is a new transaction that meets the requirements, the service registers correspondence of wallets, i.e. it determines what MHC wallet will be replenished while transferring funds from the given ETH address. Then the server looks for new transactions transferred to system’s general ETH address. If there are new transactions, service processes them and looks for corresponding address. If it is identified, service transfers given token amount from the general MHC address to user’s MHC address, if transfer limit is not exceeded. If transfer was not completed for any reason, transaction is marked as incompleted. When server will look for new transactions, it will attempt to complete incompleted transaction till it is completed successfully. 
