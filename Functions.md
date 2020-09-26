# deposit()
    This function facilitates a deposit of ether (and later erc20) into the contract. 
    The ether will be safely stored and an account is created for the depositor address to store their balance. Account is a struct that contains address?, totalDeposits, currentBalance


# withdraw()
    This function facilitates the withdrawal of ether (and later erc20) from the contract.
    10% of the deposited ether will be deducted and distributed to all accounts.
    The remaining 90% will be safely returned to its owner address. 
    The account balance should then be set to zero.
    All zero balance accounts will be removed from storage.


# createAccount()
    This function is called from deposit() if msg.sender doesn't already have an account. 
    The address is added to the accounts mapping and the transactors array.


# updateBalance()
    This function is called from deposit() if msg.sender already has an account. It will simply add msg.value to the account balance.


# distribute()
    This function is called from withdraw(). It takes 10% of the intial deposit and divides it amongst all accounts based on their current share of the deposit pool.
    



    
    


