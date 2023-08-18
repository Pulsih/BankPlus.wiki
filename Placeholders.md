**IMPORTANT!** In order to use these placeholders you MUST download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) or they won't work!

`Support Formatting`: Means that the placeholder will return a number, and you can choose a format (not all numbers are formattable), for example: __%bankplus_capacity_formatted%__ / __%bankplus_capacity_formatted_long%__ / __%bankplus_capacity_formatted_long%__

`Support Specify BankName`: Means that you can choose the target bank from where taking the informations, example: __%bankplus_capacity{Bank2}%__

Identifier | Support Formatting | Support Specify BankName | Description
------------- | ------------- | ------------- | -------------
%bankplus_balance% | yes | yes | Returns the bank balance of the player.
%bankplus_banktop_money_{num}% | no | no | Returns the money of the player in the selected position of the banktop. (config.yml to format)
%bankplus_banktop_name_{num}% | no | no | Returns the name of the player in the selected position of the banktop.
%bankplus_banktop_position% | no | no | Returns the position of the player in the banktop.
%bankplus_calculate_deposit_taxes_number_{num}% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of money to deposit (num).
%bankplus_calculate_deposit_taxes_percentage_{num}% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected percentage of player bank balance (num).
%bankplus_calculate_withdraw_taxes_number_{num}% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of money to withdraw (num).
%bankplus_calculate_withdraw_taxes_number_{num}% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of taxes (num).
%bankplus_calculate_withdraw_taxes_percentage_{num}% | yes | yes | Returns the amount of money that would have been taken when making a transaction with the selected amount of taxes (num).
%bankplus_capacity% | yes | yes | Returns the capacity of the bank.
%bankplus_debt% | yes | no | Returns the debt of the player.
%bankplus_deposit_taxes% | no | no | Returns taxes rate for the deposit transactions.
%bankplus_interest_cooldown% | no | no | Returns how much time is left for the interest to be given.
%bankplus_interest_cooldown_millis% | no | no | Returns the cooldown but in milliseconds.
%bankplus_interest_rate% | no | yes | Returns the rate of the interest for that player.
%bankplus_level% | no | yes | Returns the current level of the bank.
%bankplus_next_level% | no | yes | Returns the next level of the bank.
%bankplus_next_level_capacity% | yes | yes | Returns the next bank level capacity.
%bankplus_next_level_interest_rate% | no | yes | Returns the next bank level interest rate.
%bankplus_next_level_offline_interest_rate% | no | yes | Returns the next bank level offline interest rate.
%bankplus_next_interest% | yes | yes | Returns the expected amount of money from the next interest.
%bankplus_next_level_cost% | yes | yes | Returns the price to upgrade the bank.
%bankplus_offline_interest_rate% | no | yes | Returns the rate of the offline interest for that player.
%bankplus_withdraw_taxes% | no | no | Returns taxes rate for the withdraw transactions.